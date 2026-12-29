# Auto Apply: Tsenta search → Claude tailoring → Tsenta submit

An agent pipeline for applying to jobs: [Tsenta](https://tsenta.com)'s MCP server finds
postings and submits applications, Claude writes a resume tailored to each posting, and
this package runs the deterministic checks in between, so nothing fabricated, duplicated
or off-policy reaches an employer.

The agent steps are in [`.claude/skills/tsenta-apply/SKILL.md`](../../.claude/skills/tsenta-apply/SKILL.md).

## Why not Tsenta's built-in Auto Apply?

Tsenta can apply on a schedule by itself, but it tailors with its own optimizer and needs
the Power plan. The per-job MCP tools work on every plan, and two of them matter here:

| Tool | Resume that reaches the employer | Form fields filled from |
|---|---|---|
| `apply-to-job` | Tsenta re-tailors your saved resume (HONEST/AGGRESSIVE), or sends it as-is with `OFF` | Tsenta profile |
| `apply-with-custom-resume` | **Your PDF, verbatim** (no re-render) | The `profile` JSON you pass |

This pipeline uses `apply-with-custom-resume`, so Claude's resume is exactly what gets sent.
Two consequences drive the design:

1. **The PDF is final once uploaded.** A hallucinated tool or a changed job title cannot be
   caught later, so `gate` checks the PDF's extracted text first.
2. **Form answers come from the profile, not the PDF.** `profile` builds and validates that
   JSON, and `gate` warns when profile and resume disagree (e.g. different emails).

## Workflow

```
 FIND            Tsenta get-job-recommendations → get-jobs-by-ids (full JD)
   │             filter: supported ATS, YOE, degree, sponsorship, eligibility
   ▼
 TAILOR          Claude + sai-resume-tailor → runs/<job>/resume.pdf
   │             (evidence map → LaTeX → build → visual check → originality)
   ▼
 GATE            cli gate: dedupe · daily cap · never-claim · banned phrases · fixed titles
   │             blocked → fix the resume, never the rules
   ▼
 ROUTE by ATS ───────────────────────────────┬──────────────────────────────────────
   │ Greenhouse, Ashby (Lever: built, on test) │ everything else (Workday, Oracle,
   ▼                                          ▼  iCIMS, SuccessFactors, SmartRecruiters…)
 FILLER (ours)                              TSENTA
   plan  : read form from public API,         request-resume-upload → cli upload
           answer each field from approved    → check-custom-resume
           data; unknown required → STOP      → apply-with-custom-resume
   fill  : real browser, read-back verify,      (PDF verbatim, form from profile)
           screenshot                         
   review: Sai approves the screenshot        
   submit: --submit (captcha → hand to Sai)   
   │                                          │
   └──────────────────┬───────────────────────┘
                      ▼
 RECORD          cli record → ledger.jsonl ; Tsenta get-application-status for Tsenta jobs
```

Why two submit paths: our filler is free, shows every answer before sending and keeps the
answers under your control, but only covers public, login-free forms. Tsenta handles the
login-based ATSes and costs one credit per application.

## Modules

- `auto_apply/guard.py`: parses Tsenta's `resumeInstructions` ("Never claim: A, B/C." and
  quoted phrases after "never"/"no"/"do not") into rules, then checks resume text:
  never-claim tools and banned phrases are errors; each profile job title must appear
  verbatim (error); employers and the contact email are checked as warnings.
- `auto_apply/profile.py`: extracts the profile from a `get-resume-profile` response and
  lists empty required fields.
- `auto_apply/upload.py`: validates the PDF (header, trailer, 5 MB limit) and PUTs it to
  the presigned URL, so the bytes never pass through the agent's context.
- `auto_apply/ledger.py`: JSONL log; dedupes on normalized URLs (tracking parameters
  stripped) and job ids; counts today's applications for the cap.
- `auto_apply/cli.py`: `profile`, `gate`, `upload`, `record`, `list`.
- `auto_apply/voice.py`: hands-free mode: spoken read-backs, the "submit <company>" check tied to a digest
  of what was read, dictated-URL parsing, the hands-on list (see Hands-free mode below).
- `auto_apply/filler/`: our own form filler (Greenhouse, Lever, Ashby).
  - `schema.py` reads the form from `boards-api.greenhouse.io/v1/boards/{board}/jobs/{id}?questions=true`
    (field names there are the DOM ids on the form, so nothing is guessed from HTML).
  - `answers.py` resolves each field from the profile, `runs/answers.json` rules and optional
    per-job answers. `"ASK"` rules and unknown required questions block the run.
  - `greenhouse.py` fills with Playwright (text, file upload, type-ahead selects, checkboxes),
    reads every value back, screenshots, and submits only with `--submit`.
  - `domform.py` handles Lever and Ashby, which publish no form API: it opens the apply page,
    reads every question from the page (one small selector profile per system), and fills
    text, files, dropdowns, radios, checkboxes, Ashby Yes/No buttons and location look-ups.
    Name, email and phone are recognised by label; everything else uses the same answer rules.
  - `cli.py`: `python -m auto_apply.filler.cli plan|fill <job url> --pdf <resume> [--submit]`.
    `--test-fill` fills a blocked form for testing and can never be combined with `--submit`.
    When a form is blocked, the open questions (with options) are written to
    `<resume folder>/questions.json` for drafting; drafted answers in `answers.json` there are
    checked against the never-claim list and banned phrases before any form is opened.

The design follows how client-side autofill tools are built (per-ATS form locators, a
field-category/answer layer, events that React forms register), learned by static analysis
of public extensions; the code here is written from scratch.

## Hands-free mode (voice)

For when Sai can't touch the phone: he searches, picks a job or dictates a link, answers form questions and
approves the submit by voice. The agent steps are in
[`.claude/skills/voice-apply/SKILL.md`](../../.claude/skills/voice-apply/SKILL.md); the parts that must not
rely on the agent's judgment are code in `auto_apply/voice.py`:

| Screen workflow | Voice workflow | Enforced by |
|---|---|---|
| Sai reads the plan table and the screenshot | Every answer is read aloud (`filler.cli plan --speak`, `voice readback-tsenta`) | read-back text built from the same plan the filler sends |
| Sai approves in chat | Sai says "submit <company>" | `--voice-confirm` / `voice confirm`: needs "submit" and the company, refuses "don't", "wait", "cancel"; a bare "yes" is refused |
| Screenshot shows what was filled | The approval is tied to what he heard | a digest of every answer and the resume PDF; any change after the read-back, a different job, or a read-back older than 30 minutes refuses the submit |
| Pasting a link | Dictating it ("jobs dot lever dot co slash acme") or "the link I emailed myself" | `voice url` turns speech into a URL; Gmail read finds the emailed one |
| Captcha, password, verification link | Hands-on list for later | `voice later add/list` |

Account creation: login-based ATSes go through Tsenta, which signs in or creates the account. Our filler only
fills public, login-free forms, and passwords are never taken by voice (they would sit in the transcript).

**On the phone:** the Claude app session is the agent; turn on the phone's own voice control (iOS Voice
Control, Android Voice Access) so dictating, sending and having replies read aloud need no touch. Pick **Auto**
mode and start the session with only this repository attached, so no permission prompt waits for a tap
(`permissions/POLICY.md`).

## Setup

```bash
cd projects/auto-apply
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
```

Needs `pdftotext` (poppler-utils) for `gate`, Chromium for the filler (set `REA_CHROMIUM` to its path), and LaTeX for the resume build
(`texlive-latex-base texlive-latex-extra texlive-fonts-recommended`).

Personal data (profile, instructions, resumes, job descriptions, ledger) lives in `runs/`,
which is git-ignored because this repository is public.

### Docker

The `Dockerfile` packs Python, the requirements, `pdftotext` and Chromium into one image, so nothing
above has to be installed by hand. `runs/` is never copied into the image (`.dockerignore`); it is
mounted from your machine at run time, so your data stays on disk and out of the image.

```bash
docker build -t auto-apply .                                  # add --build-arg WITH_LATEX=true for LaTeX
docker run --rm auto-apply                                    # runs the offline tests
docker run --rm -v "$PWD/runs:/app/runs" auto-apply python -m auto_apply.cli list
```

On Linux, add `--user "$(id -u):$(id -g)"` to `docker run` so files the container writes to `runs/`
belong to you.

## Tests

Offline, with a made-up candidate:

```bash
.venv/bin/python -m pytest
```

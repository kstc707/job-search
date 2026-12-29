# Auto-apply pipeline in a container.
#
# Build (from projects/auto-apply):
#   docker build -t auto-apply .
#   docker build -t auto-apply --build-arg WITH_LATEX=true .   # also install LaTeX for resume builds
#
# Run the offline tests (the default command):
#   docker run --rm auto-apply
#
# Run the CLI against your real data. runs/ is never copied into the image (see .dockerignore);
# it is mounted from your machine, so the ledger and resumes stay on disk after the container exits:
#   docker run --rm -v "$PWD/runs:/app/runs" auto-apply python -m auto_apply.cli list

# Debian 12 (bookworm): a distribution Playwright's --with-deps installer supports.
FROM python:3.12-slim-bookworm

# Optional LaTeX for building resume PDFs (large: several hundred MB).
ARG WITH_LATEX=false

# poppler-utils: pdftotext, used by `cli gate` to read the PDF the way an ATS parser does.
# libatomic1: needed by the Node runtime inside Playwright's driver.
RUN apt-get update \
 && apt-get install -y --no-install-recommends poppler-utils libatomic1 \
 && if [ "$WITH_LATEX" = "true" ]; then \
      apt-get install -y --no-install-recommends \
        texlive-latex-base texlive-latex-extra texlive-fonts-recommended; \
    fi \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Dependencies first: this layer is cached and only rebuilt when requirements.txt changes.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Chromium for the form filler, installed by the same Playwright version pip just installed.
# The filler reads the browser path from REA_CHROMIUM, so link it to a fixed location.
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright
RUN python -m playwright install --with-deps chromium \
 && chrome="$(find /ms-playwright -path '*chromium-*' -type f -name chrome | head -n 1)" \
 && test -n "$chrome" \
 && ln -s "$chrome" /usr/local/bin/chrome
ENV REA_CHROMIUM=/usr/local/bin/chrome

# The code itself (changes most often, so it comes last).
COPY pytest.ini .
COPY auto_apply ./auto_apply
COPY tests ./tests

# Run as a normal user, not root; /app/runs is where your data volume is mounted.
RUN useradd --create-home app && mkdir -p /app/runs && chown -R app /app
USER app

ENV PYTHONUNBUFFERED=1
CMD ["python", "-m", "pytest", "-q"]

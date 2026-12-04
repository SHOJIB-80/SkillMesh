# SkillMesh AI

SkillMesh AI is a Django web application that compares resume evidence with a job posting, estimates role fit, and creates a prerequisite-ordered learning roadmap for skill gaps. Users can provide a resume, paste or fetch a job description, and optionally include evidence from public GitHub repositories.

The score is an explainable estimate based on extracted information, not a hiring decision. Users can review and edit extracted profile and job details before analysis.

> **Current repository status:** The reviewed `main` revision contains unresolved Git conflict markers in `analyzer/net.py` and `analyzer/github.py`. These files are invalid Python as committed, and the Django application cannot currently import its API modules. The setup commands below describe the configured application but cannot complete successfully against this revision until those syntax errors are resolved. No runtime or test execution is claimed here.

## Features

- **Resume parsing:** Extracts text from PDF, DOCX, TXT, and Markdown files. Resume files are limited to 5 MB; PDF extraction processes up to 15 pages. Scanned PDFs are not OCR-processed by the server.
- **Job input:** Accepts pasted text, a public job-page URL, or a screenshot. Screenshot OCR runs in the browser with Tesseract.js; the image itself is not uploaded. URL fetching rejects private or non-public IP destinations and revalidates redirects; login-walled pages must be entered manually.
- **Profile and requirement review:** Shows extracted skills, evidence, experience, seniority, education, and hard requirements. Users can add, remove, or edit skill classifications before running the comparison.
- **Optional AI extraction:** Uses Anthropic Claude structured extraction when configured. Rule-based extraction is the fallback when the API is unavailable or not configured.
- **Explainable fit report:** Scores required skills, preferred skills, experience, domain, and education. Shows per-skill estimated and required levels, evidence, gaps, score caps, quick wins, and an optional resume-to-GitHub cross-check.
- **GitHub analysis:** Infers skills from public repository languages, dependency manifests, and tooling/configuration files—not profile bios. GitHub sign-in is optional and requests no scopes; unauthenticated visitors have a configurable analysis allowance.
- **Learning roadmap:** Orders missing and partially matched skills by prerequisites, assigns effort and difficulty estimates, and attaches cached or discovered learning resources and project ideas.
- **Roadmap exports and TutMesh:** Exports roadmaps as JSON or PDF, or opens them in TutMesh. TutMesh stores roadmaps, notes, completion state, resource/topic checklists, and study activity in the browser's `localStorage`.
- **Resource discovery and review:** Supports curated resources, YouTube discovery, web search, Coursera syllabus topic extraction, resource quality scoring, and link checks. Live discovery depends on network access and optional API keys; seeded content can be used without those keys.
- **Local history and display:** Saves analysis history and progress in the browser, includes a light/dark theme toggle, and supports printing reports.

## Technology stack

| Layer | Technology | Use in this project |
|---|---|---|
| Backend | Python, Django | Web application, templates, JSON endpoints, admin, and management commands |
| Frontend | HTML, CSS, vanilla JavaScript | Dashboard, browser-side state, exports, and TutMesh |
| OCR | Tesseract.js | In-browser screenshot text recognition |
| Database | PostgreSQL | Taxonomy and learning-resource data; configured through `DATABASE_URL` |
| AI extraction | Anthropic Python SDK | Optional structured resume and job extraction |
| Document parsing | pypdf, python-docx | PDF and DOCX text extraction |
| HTTP and HTML parsing | requests, Beautiful Soup | External page retrieval and parsing |
| PDF output | ReportLab | Roadmap PDF generation |
| Static files / WSGI | WhiteNoise, Gunicorn | Static-file serving and WSGI server dependencies |
| Deployment configuration | Vercel Python runtime | `vercel.json` configures `skillmesh/wsgi.py` for Python 3.11 |

Python dependency ranges are listed in [`requirements.txt`](requirements.txt). The repository also contains `package.json` and `package-lock.json` for `@vercel/analytics`; the application frontend does not define an npm build or test script.

## Project structure

```text
.
├── analyzer/                 Extraction, scoring, roadmaps, API views, and tests
│   ├── documents.py          In-memory PDF/DOCX/TXT/Markdown extraction
│   ├── github.py             Public-repository skill inference
│   ├── llm.py                Optional Claude structured extraction
│   ├── net.py                Guarded outbound HTTP fetching
│   ├── roadmap.py            Prerequisite ordering and study schedule
│   ├── scoring.py            Fit score and evidence breakdown
│   ├── urls.py               JSON API routes
│   └── tests.py              Django tests for application behavior
├── docs/                     Documentation content app and routes
├── resources/                Learning-resource models, discovery, and commands
│   ├── data/                 Curated resource and video-candidate data
│   └── management/commands/  Resource seeding, discovery, and link checks
├── skillmesh/                Django settings, root URLs, WSGI, and ASGI entry points
├── taxonomy/                 Skill model, normalization, seed data, and command
├── web/                      Dashboard and TutMesh templates, static JS/CSS, middleware
├── .env.example              Environment-variable reference
├── build.sh                  Dependency installation and static collection script
├── manage.py                 Django management entry point
├── requirements.txt          Python dependencies
└── vercel.json               Vercel Python deployment configuration
```

## Architecture

The Django application serves the HTML interface and JSON API from one project. Browser JavaScript sends resume and job inputs to the API, renders extraction results for user correction, and requests a deterministic fit report and roadmap. Resource data is looked up from Django models, with optional live discovery filling cache gaps. The browser stores analysis history and TutMesh progress locally; resume and job text are processed for the request rather than saved as user records.

```text
Browser (dashboard / TutMesh)
    ├── screenshot OCR and local history/progress
    └── Django pages and /api/* JSON endpoints
             ├── resume/job extraction → skill normalization
             ├── scoring → roadmap generation
             ├── PostgreSQL taxonomy and resource cache
             └── optional Anthropic, GitHub, YouTube, and web-search services
```

## Prerequisites

- Python 3.11 or later is appropriate for the configured Vercel runtime; the repository does not declare a separate local Python version.
- A PostgreSQL database and a valid PostgreSQL connection URL. The Django settings do not configure SQLite as a fallback.
- `pip` and a POSIX-compatible shell for the commands below. `build.sh` is a Bash script.
- Optional service credentials only for the corresponding integrations, described under [Configuration](#configuration).

## Installation and local setup

Run commands from the repository root. The following uses a POSIX shell:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` before running Django commands:

1. Set `DATABASE_URL` to a reachable PostgreSQL database using the format documented in `.env.example`.
2. Replace the sample `DJANGO_SECRET_KEY` with a private random value.
3. For local development, set `DJANGO_DEBUG=True` and include `localhost,127.0.0.1` in `DJANGO_ALLOWED_HOSTS`.

Then initialize the schema and base data:

```bash
python manage.py migrate
python manage.py seed_taxonomy
python manage.py seed_resources
```

Optional network-based resource initialization:

```bash
python manage.py seed_videos
python manage.py refresh_topics
```

`seed_videos` checks candidate YouTube resources with oEmbed. `refresh_topics` fetches public course syllabus information and includes polite pauses; it can take time and requires external network access. The app can use the curated resources without running these optional discovery commands.

> The unresolved Python conflict markers noted above currently prevent normal Django startup and command execution in this repository revision.

## Configuration

Django loads a root `.env` file when present. [`\.env.example`](.env.example) lists the available settings. Do not commit populated secrets.

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django signing key; must be changed from the development fallback for non-debug deployments. |
| `DJANGO_DEBUG` | Enables/disables Django debug mode. |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated host names accepted by Django. |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | Comma-separated trusted origins for CSRF checks. |
| `DATABASE_URL` | PostgreSQL connection URL; required for database operations. |
| `ANTHROPIC_API_KEY` | Enables Claude extraction. `ANTHROPIC_MODEL` selects the configured model; the code default is `claude-opus-5-5`. `LLM_ENABLED` can disable LLM calls. |
| `YOUTUBE_API_KEY` | Enables YouTube Data API resource discovery. |
| `BRAVE_SEARCH_API_KEY` | Enables Brave-powered web search; keyless search paths are also implemented. |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | Configure optional GitHub OAuth sign-in. |
| `GITHUB_OAUTH_REDIRECT_URI` | Optional OAuth callback URI override. |
| `GITHUB_TOKEN` | Optional GitHub API token for server-side requests. |
| `GITHUB_FREE_ANALYSES` | Unauthenticated GitHub analysis allowance; defaults to `1`. |
| `DISCOVERY_BUDGET_SECONDS` | Per-analysis time budget for live resource discovery; defaults to `25`. |
| `RATE_LIMIT_PER_MIN` | General rate-limit setting; defaults to `20`. Some API routes also define route-specific limits. |
| `DJANGO_SSL_REDIRECT` | Controls HTTPS redirect behavior when debug mode is disabled; defaults to enabled. |

The `.env.example` file also includes database-provider notes and example host/origin formats. Configure values for the actual environment rather than using its placeholders.

## Database and seed data

The configured database backend is selected from `DATABASE_URL` using `dj-database-url`; PostgreSQL connections require the `psycopg2-binary` dependency. Django migrations create the schema. Seed the skill taxonomy before resources so resource records can refer to their skills.

| Command | Purpose |
|---|---|
| `python manage.py migrate` | Apply Django migrations. |
| `python manage.py seed_taxonomy` | Load/update skills, aliases, prerequisites, and related-skill data. |
| `python manage.py seed_resources` | Load curated free resources and the YouTube channel trust list. |
| `python manage.py seed_videos` | Verify configured candidate videos and store accepted entries. |
| `python manage.py refresh_topics` | Discover and cache course syllabus topics. |
| `python manage.py refresh_resources --limit 40` | Discover resources for up to 40 skills. |
| `python manage.py check_links` | Check active cached links and deactivate dead or paywalled resources. |

## Running the application

After the environment and database are configured and the current Python syntax errors are resolved, start Django's development server from the repository root:

```bash
python manage.py runserver
```

Django's default development address is `http://127.0.0.1:8000/`. The `build.sh` script installs Python dependencies and runs `collectstatic`; the Vercel configuration routes requests to `skillmesh/wsgi.py`. A PostgreSQL `DATABASE_URL` must be supplied in the deployment environment. No live deployment is asserted by this repository documentation.

To access the Django admin after creating an administrator account:

```bash
python manage.py createsuperuser
```

Then open `/admin/` on the running application.

## Application workflow

1. Upload a PDF, DOCX, or TXT resume, or provide profile information through GitHub analysis.
2. Enter a public job URL, paste the job text, or provide a screenshot for browser-side OCR.
3. Review the extracted information, correct skill names and classifications, and adjust experience and education details.
4. Set weekly study time and choose whether preferred skills belong in the plan.
5. Run the analysis to view the evidence-weighted score, per-skill levels, gaps, and learning roadmap.
6. Save the result in local browser history, export the roadmap to JSON/PDF, or open it in TutMesh to track completion and study activity.

Roadmaps are generated from the current analysis; they are not employment recommendations or guarantees of hiring outcomes. Non-skill requirements such as work authorization or licences are surfaced for the user to verify rather than independently validated.

## API

All API routes are under `/api/`. JSON POST routes expect a JSON object unless noted. They do not require a user account; GitHub analysis has its own free-use limit and optional OAuth sign-in behavior.

| Method | Path | Purpose and input |
|---|---|---|
| `GET` | `/api/health/` | Reports whether optional LLM, YouTube, web-search, and GitHub-token configuration is present. |
| `POST` | `/api/resume/parse/` | Multipart upload with field `file`, or JSON `{ "text": "..." }`; returns an extracted `profile`. |
| `POST` | `/api/job/scrape/` | JSON `{ "url": "..." }`; fetches a public job page and returns extracted text. Login walls and rejected URLs return errors. |
| `POST` | `/api/job/parse/` | JSON `{ "text": "..." }`; returns structured job requirements. |
| `POST` | `/api/github/analyze/` | JSON `{ "username": "..." }` (username or GitHub profile URL); returns skills inferred from public repositories. |
| `GET` | `/api/github/status/` | Returns the current browser session's GitHub sign-in and free-analysis status. |
| `POST` | `/api/analyze/` | Accepts `job`, `profile`, optional `github`, `hours_per_week`, and `include_preferred`; returns the score report and roadmap. |
| `POST` | `/api/roadmap/pdf/` | Accepts a roadmap export document. Returns a JSON response with base64 PDF data; `?format=pdf` returns a raw PDF. |
| `POST` | `/api/reader/` | JSON `{ "url": "..." }`; returns article blocks for the in-app reader when the URL is permitted. |

API responses are marked `Cache-Control: no-store, max-age=0`. Route-specific rate limits are applied to analysis, uploads, scraping, GitHub analysis, PDF generation, and reader requests.

## Data handling and security controls

- Resume uploads use Django's in-memory upload handler and are parsed from memory. Resume and job text are not persisted as user records by the analysis endpoints.
- When LLM extraction is used, email addresses, phone numbers, street addresses, and common profile links are redacted before the document text is sent to Anthropic. External LLM processing is therefore optional, not local-only processing.
- Job-page fetches accept HTTP(S) on standard web ports, reject non-public address resolutions, revalidate redirects, and enforce time and response-size limits. The fetcher documents a DNS-rebinding window; deployment egress controls are not supplied by the repository.
- Screenshot OCR executes in the browser. The image is not sent to the server.
- Analysis history and TutMesh progress use browser `localStorage`; clearing browser data or using the in-app delete action removes those local records.
- Django middleware adds a Content Security Policy and privacy-related headers; API responses are not cacheable. Production security settings are conditional on `DJANGO_DEBUG=False`.
- GitHub OAuth requests no scopes and is used to lift the application's GitHub analysis allowance. Public repository data is inspected; private repositories are not accessed.

## Testing

The repository includes Django tests in `analyzer/tests.py` and `resources/tests.py`. Run them from the root with a working `.env` and PostgreSQL database:

```bash
python manage.py test
```

Tests were not executed as part of this README update. In the reviewed revision, unresolved conflict markers in `analyzer/net.py` and `analyzer/github.py` prevent Python from importing the application, so the test command is currently blocked as well.

## Known limitations

- The checked-in `analyzer/net.py` and `analyzer/github.py` contain unresolved Git conflict markers and are not valid Python. This prevents the Django application, management commands, and tests from running from the reviewed revision.
- The database settings require a configured PostgreSQL `DATABASE_URL`; SQLite is not configured as the local default, despite the prior README describing it.
- Job pages requiring authentication or blocking automated requests cannot be scraped. Users can paste the description or use a screenshot instead.
- Resume extraction does not OCR scanned PDF documents. Screenshot OCR is available for job input in the browser.
- Fit levels and GitHub-derived levels are heuristic estimates based on available resume/repository evidence; they do not represent verified competency or a hiring decision.
- GitHub analysis is limited to public, non-fork repositories and subject to GitHub API rate limits. Optional credentials change available rate limits or access to integrations.
- Live resource discovery depends on external services and network availability. Resource cache and syllabus freshness depend on the management commands being run.
- TutMesh progress is browser-local and has no account-based synchronization.

## Deployment configuration

`vercel.json` configures a Python 3.11 Vercel function using `skillmesh/wsgi.py`. `build.sh` installs `requirements.txt` and collects static files into `staticfiles/`. Deployment requires environment configuration, including a non-placeholder Django secret, allowed hosts, and a PostgreSQL `DATABASE_URL`. The repository does not establish that the current revision is successfully deployed.

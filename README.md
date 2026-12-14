# LeadForge

LeadForge preserves a Python lead normalization, enrichment, scoring and outreach-draft pipeline with a React portfolio frontend.

## Recovery source scope

Original contact datasets, generated reports, logs, screenshots and unverified binary assets are excluded. All data under `data/examples/` is synthetic, uses reserved .invalid domains, and must never be enriched or contacted. No real leads or credentials are supplied.

## Architecture

- `scripts/normalize_*.py`: convert owner-supplied authorized source exports into the schema in data/SCHEMA.md.
- `scripts/compile_leads.py`: combines normalized source files and deduplicates records.
- `scripts/prefilter.py` and `scripts/quota_check.py`: apply eligibility and allocation rules.
- `scripts/enrich_pipeline.py`, `scripts/enrich_3b.py`, and `scripts/enrichers/`: optional external API integrations.
- `scripts/scoring_engine.py`: scores locally supplied records and writes a report.
- `scripts/generate_linkedin_dms.py`: generates local message drafts; it does not send messages.
- `pipeline.py`: orchestrates scripts through fixed Python subprocess commands.
- `frontend/`: React presentation frontend.

## Configuration and execution boundary

Copy .env.template to an untracked local .env only in a trusted development environment and configure the integrations you explicitly intend to use. All keys are blank in the template; no default credentials are supplied. Do not commit secrets, real contact records, API responses, or generated reports.

The full pipeline is not an offline demo: it performs enrichment requests and writes files. Even --dry-run creates the logs directory at import time. Do not run the pipeline on the synthetic fixtures or treat --dry-run as zero side effects. Individual scoring and normalization scripts also write outputs at fixed paths. Dependency installation, API access, application execution and deployment require separate review.

The fixture data/examples/synthetic_normalized.csv matches the 43-column normalized schema. It is deliberately outside default input paths; copying it to a working input is an explicit owner action. data/examples/synthetic_outreach.csv includes additional fields consumed by the local outreach draft generator. Scripts expecting source-provider-specific exports still require authorized private inputs; those exports are not simulated here.

## n8n and hosting

The prior n8n export is omitted because its embedded commands require syntax and path corrections and a separately reviewed execution environment. No n8n workflow is imported or activated by this source tree. See docs/integrations.md.

The frontend's portfolio metrics are historical presentation text, not new validation results. This recovery does not establish runtime correctness or dependency safety.

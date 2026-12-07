# Data

`sample_postings.csv` is a 20-row random sample of the cleaned target-role postings (analyst, data science, AI/ML), with descriptions cut to 300 characters. It is written by `analysis.ipynb` (section 4).

## What's withheld and why

`data/raw/` (the database snapshot) and `data/clean/` (the full cleaned CSV) are gitignored:

- **Size.** The snapshot of the daily collector's SQLite database is about 100 MB.
- **Personal info.** Some posting descriptions name recruiters or include their emails or phone numbers. The notebook scrubs emails and phone numbers, but names can remain in free text, so full descriptions stay out of the repo.
- **Ownership.** Posting text belongs to the companies. Republishing thousands of full descriptions isn't appropriate; the analysis only publishes aggregate counts and percentages.

To rebuild the data, see "How to reproduce" in the main README.

## Data dictionary

One row per posting. Columns are in the order they appear in `sample_postings.csv`.

| Field | Type | Meaning |
|---|---|---|
| company | string | Company name as stored by the collector |
| ats | string | Source job board API: `greenhouse` or `lever` |
| board_token | string | The company's board slug in that API (matches `boards.csv`) |
| ats_job_id | string | Posting ID from the source API |
| title | string | Job title as posted |
| location | string | Location as posted (free text, not standardized) |
| posted_at | date | Date the posting was first published (Greenhouse `first_published`, Lever `createdAt`), UTC |
| description | string | Posting text with HTML stripped; emails replaced with `[email]` and phone numbers with `[phone]`. Cut to 300 characters in the sample |
| url | string | Link to the posting |
| first_seen | timestamp | First daily collector run (UTC) that returned the posting. Can be before Oct 25 if the posting was already open when collection started |
| last_seen | timestamp | Most recent daily run (UTC) that returned the posting |
| job_id | string | `ats_job_id` prefixed `gh_` (Greenhouse) or `lv_` (Lever). Unique key; the notebook keeps one row per job_id |
| role | string | Role from title regex: `ai_ml`, `data_science`, `analyst`, or `other`. First match wins in that order. The sample is drawn before director/VP/head-of titles are dropped |

## Derived fields (in the notebook, not the CSV)

| Field | Type | Meaning |
|---|---|---|
| one column per tool (`SQL`, `Python`, ... `Docker/K8s`) | bool | Whether the description matches that tool's regex. 20 tools, defined in `TOOLS` in section 5a |

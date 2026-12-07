# Tool Stacks Across Data and AI Roles

**Jonah Schwartz** · INFO 4617 Web Data Science · Final Project

Which tools and skills show up most in data analyst, data scientist, and AI/ML job postings at tech companies, and how much do those three roles' tool stacks overlap? I use every posting that was open on 25 tech and health tech company job boards between Oct 25 and Nov 29, 2026, collected daily from the public Greenhouse and Lever job board APIs by my own scraper. I classify each posting's role from its title and match tools like SQL, Python, Tableau, Spark, dbt, cloud platforms, and LLM frameworks with a keyword dictionary. The output is a share-of-postings comparison across roles plus an overlap score for each role pair, so students can see whether analyst and AI tracks really need different preparation. Full proposal: [proposal.md](proposal.md). Written report: [report.md](report.md).

## Repo layout
```
README.md                  this file
proposal.md                project proposal (Oct 25)
report.md                  written report
analysis.ipynb             cleaning, analysis, and figure (runs top to bottom)
collect.py                 one-off snapshot collector from the proposal stage
boards.csv                 the 29 job boards in scope
requirements.txt           Python dependencies
data/README.md             data dictionary and what's withheld
data/sample_postings.csv   20-row sample of the cleaned data
figures/                   saved figures
```

## Data

**Source.** Public job board APIs from Greenhouse (`boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true`) and Lever (`api.lever.co/v0/postings/{token}?mode=json`). No keys or HTML scraping. [boards.csv](boards.csv) lists the 29 boards I planned on. Four of them (Oscar Health, Clover Health, Included Health, Lyra Health) were never added to the daily collector, so the analysis covers 25 boards: 22 Greenhouse and 3 Lever.

**Collection.** Postings come from my daily collector, [job-market](https://github.com/Jonah-Schwartz521/job-market), which runs on a cron job on a VPS every day at 06:34 UTC. It pulls each board once a day, retries with backoff on errors, and writes to an append-only SQLite database: one row per posting, with the first and last day it was seen. A posting is only marked closed after a successful fetch no longer returns it, so a failed request never drops data. Between Oct 25 and Nov 29 it ran all 36 days, and every board was fetched successfully every day. Requests are spaced at least 1 second apart per host, capped at 3 attempts, and only hit documented public endpoints whose paths robots.txt allows (checked Oct 25; see [proposal.md](proposal.md)). During the study window the daily collector sent the default `python-requests` User-Agent, which was an oversight; on Dec 7 I changed it to send a User-Agent naming the project and linking its repo. [collect.py](collect.py) in this repo is the one-off collector from the proposal stage and has always sent a User-Agent that identifies the project and me.

**Records.** 5,417 unique postings with a description were open at some point in the window. After dropping director, VP, and head-of titles, 332 fall in the three target roles: 182 AI/ML, 80 data science, 70 analyst. A posting open for the whole window counts once.

**Cleaning.** [analysis.ipynb](analysis.ipynb) reads a snapshot of the collector's database, keeps Greenhouse and Lever postings open in the window on the boards in `boards.csv`, replaces emails and phone numbers in the description text, classifies role from title, and keeps one row per job ID. Field definitions: [data/README.md](data/README.md).

**Left out of the repo.** `data/raw/` and `data/clean/` are gitignored. The database snapshot is about 100 MB, some descriptions name recruiters or include their contact info, and the posting text belongs to the companies, so republishing it in full isn't appropriate. The repo includes a 20-row sample, [data/sample_postings.csv](data/sample_postings.csv), with descriptions cut to 300 characters.

## Methods
I classify each posting's role from its title with regular expressions (AI/ML first, then data science, then analyst; first match wins) and drop director, VP, and head-of titles since those are management roles. I match 20 tools in each posting's description with a keyword dictionary of word-boundary regex patterns (case-insensitive except R), so a posting counts once per tool no matter how many times it's mentioned. For each role, a tool's share is the percent of that role's postings that mention it. Overlap between two roles uses two scores: Jaccard similarity of their "core stacks" (tools mentioned in at least 20% of postings), and cosine similarity of their full share vectors, which doesn't depend on the 20% cutoff. Analysis code: [analysis.ipynb](analysis.ipynb).

## Findings
![Share of postings mentioning each tool, by role](figures/tool_share_by_role.png)

**Figure 1.** Percent of analyst (n=70), data science (n=80), and AI/ML (n=182) postings that mention each tool, from 332 postings open on 25 Greenhouse and Lever company job boards between Oct 25 and Nov 29, 2026.

- **SQL splits the roles.** It's in about 86% of analyst and 93% of data science postings, but only about 23% of AI/ML postings.
- **Python is near-universal for data science (about 91%)** but shows up in only about 63% of analyst and 50% of AI/ML postings. The AI/ML number is lower than I expected. ML postings may treat Python as a given, and the title rules pull in some AI roles that aren't coding jobs (for example, a "Technical Product Manager, Ads ML Platform" title matches `\bml\b`).
- **Each role has its own signature tools.** Analysts lean on BI and modern-data-stack tools (Looker about 27%, dbt about 26%, Tableau about 24%, Snowflake about 23%). Data science is the only role where R matters (about 54%). AI/ML has PyTorch (about 35%), Spark (about 31%), TensorFlow (about 21%), AWS (about 19%), and LLM frameworks (about 14%). LLM frameworks appear in 0% of analyst and data science postings.
- **Overlap depends on how you measure it.** By core stacks (Jaccard), data science and AI/ML overlap most (0.50: SQL, Python, Spark), then analyst vs data science (0.25) and analyst vs AI/ML (0.22). By full tool shares (cosine), analyst and data science are the closest pair (0.91), since both lean so heavily on SQL and Python. Either way, analyst vs AI/ML is the least similar pair, and SQL plus Python is the only core every role shares.

## How to reproduce
1. Install dependencies: `pip install -r requirements.txt`.
2. Get a database. Either run the [job-market](https://github.com/Jonah-Schwartz521/job-market) collector daily, or copy a consistent snapshot of a running one with `sqlite3 data/jobs.db ".backup /tmp/jobs_snapshot.db"` and save it here as `data/raw/jobs_snapshot.db`.
3. Run [analysis.ipynb](analysis.ipynb) top to bottom. It writes `data/clean/postings.csv`, `data/sample_postings.csv`, and `figures/tool_share_by_role.png`.

## AI use
I used an AI assistant to help write and debug the code (collection, cleaning, and analysis in the notebook). I also used Claude to check the repo against the grading rubric, update the documentation (this README, the data dictionary, and the notebook's markdown), fix the collector's User-Agent, and draft report.md from my notebook results. I reviewed and edited the draft, and every number in it comes from the notebook output. The research question, board list, role and tool definitions, and interpretation are mine.

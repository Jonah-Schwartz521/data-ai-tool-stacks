# Tool Stacks Across Data and AI Roles

**Jonah Schwartz** · INFO 4617 Web Data Science · Final Project

Which tools and skills show up most in data analyst, data scientist, and AI/ML job postings at tech companies, and how much do those three roles' tool stacks overlap? I collect published postings from the public Greenhouse and Lever job board APIs in weekly snapshots from Oct 25 through Nov 29, 2026, classify each posting's role from its title, and match tools like SQL, Python, Tableau, Spark, dbt, cloud platforms, and LLM frameworks with a keyword dictionary. The goal is a share-of-postings comparison across roles plus an overlap score for each role pair, so students can see whether analyst and AI tracks really need different preparation. Full proposal: [proposal.md](proposal.md).

## Data

**Source.** Public job board APIs from Greenhouse (`boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true`) and Lever (`api.lever.co/v0/postings/{token}?mode=json`) for 29 tech and health tech companies listed in [boards.csv](boards.csv) (24 Greenhouse, 5 Lever). No keys or HTML scraping.

**Collection.** [collect.py](collect.py) requests each board once with a User-Agent naming the project and my CU email, pauses 1 second between requests, retries with backoff on 429/5xx, and saves each response untouched to `data/raw/<date>/`. First snapshot collected Nov 8, 2026; weekly snapshots continue through Nov 29.

**Records.** The Nov 8 snapshot has 4,620 postings. 267 fall in the three target roles: 142 AI/ML, 71 data science, 54 analyst.

**Cleaning.** [analysis.ipynb](analysis.ipynb) merges both sources into one table, strips HTML, replaces emails and phone numbers, classifies role from title, and dedupes by job ID across snapshots. Field definitions: [data/README.md](data/README.md).

**Left out of the repo.** `data/raw/` and `data/clean/` are gitignored. The full files are large (hundreds of full job descriptions per board), some descriptions name recruiters or include their contact info, and the posting text belongs to the companies, so republishing it in full isn't appropriate. The repo includes a 20-row sample, [data/sample_postings.csv](data/sample_postings.csv), with descriptions cut to 300 characters. Running `python collect.py` and then the notebook rebuilds everything.

## Methods
Coming soon.

## Findings
![Share of postings mentioning each tool, by role](figures/tool_share_by_role.png)

**Figure 1.** Percent of analyst (n=49), data science (n=67), and AI/ML (n=140) postings that mention each tool, from 256 postings across 29 Greenhouse and Lever company job boards in November 2026.

*Preliminary: based on the first snapshot(s). Weekly snapshots continue through Nov 29.*

### Preliminary findings
- **SQL splits the roles.** It's in about 92% of analyst and 95% of data science postings, but only about 21% of AI/ML postings.
- **Python is near-universal for data science (about 95%)** but shows up in only about 59% of analyst and 51% of AI/ML postings. The AI/ML number is lower than I expected. ML postings may treat Python as a given, or the title rules may be pulling in some AI roles that don't involve coding. I'll check this next week.
- **Each role has its own signature tools.** Analysts lean on BI and modern-data-stack tools (Tableau and dbt about 31%, Looker about 27%, Snowflake about 25%). Data science is the only role where R matters (about 58%). AI/ML has PyTorch (about 37%), Spark (about 35%), cloud platforms (AWS about 24%), and LLM frameworks (about 19%), which basically never appear in the other two roles.
- **Overlap is low overall.** Data science and AI/ML overlap the most (Jaccard about 0.38: SQL, Python, Spark). Analyst and AI/ML overlap the least (about 0.18: only SQL and Python). So SQL plus Python is the shared core, and everything past that is role-specific.

## How to reproduce
Coming soon. The collector code lives in [job-market](https://github.com/Jonah-Schwartz521/job-market).

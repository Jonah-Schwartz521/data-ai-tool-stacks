# Tool Stacks Across Data and AI Roles

**Jonah Schwartz** · INFO 4617 Web Data Science · Final Project

Which tools and skills show up most in data analyst, data scientist, and AI/ML job postings at tech companies, and how much do those three roles' tool stacks overlap? I collect published postings from the public Greenhouse and Lever job board APIs in weekly snapshots from Oct 25 through Nov 29, 2026, classify each posting's role from its title, and match tools like SQL, Python, Tableau, Spark, dbt, cloud platforms, and LLM frameworks with a keyword dictionary. The goal is a share-of-postings comparison across roles plus an overlap score for each role pair, so students can see whether analyst and AI tracks really need different preparation. Full proposal: [proposal.md](proposal.md).

## Data

**Source.** Public job board APIs from Greenhouse (`boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true`) and Lever (`api.lever.co/v0/postings/{token}?mode=json`) for 29 tech and health tech companies listed in [boards.csv](boards.csv) (24 Greenhouse, 5 Lever). No keys or HTML scraping.

**Collection.** [collect.py](collect.py) requests each board once with a User-Agent naming the project and my CU email, pauses 1 second between requests, retries with backoff on 429/5xx, and saves each response untouched to `data/raw/<date>/`. First snapshot collected Nov 8, 2026; weekly snapshots continue through Nov 29.

**Records.** **Records.** The Nov 8 snapshot has 4,620 postings. After dropping director, VP, and head-of titles, 256 fall in the three target roles: 140 AI/ML, 67 data science, 49 analyst.

**Cleaning.** [analysis.ipynb](analysis.ipynb) merges both sources into one table, strips HTML, replaces emails and phone numbers, classifies role from title, and dedupes by job ID across snapshots. Field definitions: [data/README.md](data/README.md).

**Left out of the repo.** `data/raw/` and `data/clean/` are gitignored. The full files are large (hundreds of full job descriptions per board), some descriptions name recruiters or include their contact info, and the posting text belongs to the companies, so republishing it in full isn't appropriate. The repo includes a 20-row sample, [data/sample_postings.csv](data/sample_postings.csv), with descriptions cut to 300 characters. Running `python collect.py` and then the notebook rebuilds everything.

## Methods
I classify each posting's role from its title with regular expressions (AI/ML first, then data science, then analyst; first match wins) and drop director, VP, and head-of titles since those are management roles. I match 20 tools in each posting's description with a keyword dictionary of word-boundary regex patterns (case-insensitive except R), so a posting counts once per tool no matter how many times it's mentioned. For each role, a tool's share is the percent of that role's postings that mention it. Overlap between two roles uses two scores: Jaccard similarity of their "core stacks" (tools mentioned in at least 20% of postings), and cosine similarity of their full share vectors, which doesn't depend on the 20% cutoff. Analysis code: [analysis.ipynb](analysis.ipynb).

**Figure 1.** Percent of analyst (n=70), data science (n=80), and AI/ML (n=182) postings that mention each tool, from 332 postings open on 25 Greenhouse and Lever company job boards between Oct 25 and Nov 29, 2026.

### Findings
- **SQL splits the roles.** It's in about 86% of analyst and 93% of data science postings, but only about 23% of AI/ML postings.
- **Python is near-universal for data science (about 91%)** but shows up in only about 63% of analyst and 50% of AI/ML postings. The AI/ML number is lower than I expected. ML postings may treat Python as a given, and the title rules pull in some AI roles that aren't coding jobs (for example, a "Technical Product Manager, Ads ML Platform" title matches `\bml\b`).
- **Each role has its own signature tools.** Analysts lean on BI and modern-data-stack tools (Looker about 27%, dbt about 26%, Tableau about 24%, Snowflake about 23%). Data science is the only role where R matters (about 54%). AI/ML has PyTorch (about 35%), Spark (about 31%), TensorFlow (about 21%), AWS (about 19%), and LLM frameworks (about 14%). LLM frameworks appear in 0% of analyst and data science postings.
- **Overlap depends on how you measure it.** By core stacks (Jaccard), data science and AI/ML overlap most (0.50: SQL, Python, Spark), then analyst vs data science (0.25) and analyst vs AI/ML (0.22). By full tool shares (cosine), analyst and data science are the closest pair (0.91), since both lean so heavily on SQL and Python. Either way, analyst vs AI/ML is the least similar pair, and SQL plus Python is the only core every role shares.

### Preliminary findings
- **SQL splits the roles.** It's in about 92% of analyst and 95% of data science postings, but only about 21% of AI/ML postings.
- **Python is near-universal for data science (about 95%)** but shows up in only about 59% of analyst and 51% of AI/ML postings. The AI/ML number is lower than I expected. ML postings may treat Python as a given, or the title rules may be pulling in some AI roles that don't involve coding. I'll check this next week.
- **Each role has its own signature tools.** Analysts lean on BI and modern-data-stack tools (Tableau and dbt about 31%, Looker about 27%, Snowflake about 25%). Data science is the only role where R matters (about 58%). AI/ML has PyTorch (about 37%), Spark (about 35%), cloud platforms (AWS about 24%), and LLM frameworks (about 19%), which basically never appear in the other two roles.
- **Overlap depends on how you measure it.** By core stacks (Jaccard), data science and AI/ML overlap most (0.38: SQL, Python, Spark) and analyst vs AI/ML least (0.18). By full tool shares (cosine), analyst and data science are the closest pair (0.87), since both lean so heavily on SQL and Python. Either way, analyst vs AI/ML is the least similar pair, and SQL plus Python is the only shared core.

## How to reproduce
Coming soon. The collector code lives in [job-market](https://github.com/Jonah-Schwartz521/job-market).

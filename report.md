# Tool Stacks Across Data and AI Roles

**Jonah Schwartz** · INFO 4617 Web Data Science · Final Report · December 2026

## 1. Question and audience

Students heading into data jobs get the same advice over and over: learn Python and SQL. That advice is probably right, but it doesn't answer the question I actually had as a senior picking what to study before graduating. Do data analyst, data scientist, and AI/ML roles need the same preparation with different job titles on top, or are they different enough that a student should pick a lane early?

My research question was:

> Among data analyst, data scientist, and AI/ML job postings at tech companies, which tools appear in the largest share of postings, and how much do the three roles' tool stacks overlap?

The audience is students in information science and data programs who are choosing which tools to learn, plus the faculty and advisors who design those programs and give that advice. For them, the useful output isn't a single "top skills" list. It's a side-by-side comparison: which tools are shared across all three roles, which are specific to one, and how big the difference is. If the stacks mostly overlap, the shared core is what matters. If they barely overlap, specializing early pays off.

Before collecting anything, I wrote down what I expected (in [proposal.md](proposal.md)): SQL in most postings for all three roles, BI tools concentrated in analyst postings, Python near-universal for data science and AI but in under half of analyst postings, LLM frameworks almost only in AI/ML, and cloud platforms everywhere at similar rates. I also listed three results that would surprise me: LLM tooling in more than 10% of analyst postings, data science and AI/ML stacks overlapping almost completely, and SQL in fewer than half of AI/ML postings. Section 4 checks each of these.

## 2. Data

**Source.** All data comes from two public job board APIs used by applicant tracking systems:

- Greenhouse Job Board API: `boards-api.greenhouse.io/v1/boards/{token}/jobs?content=true`
- Lever Postings API: `api.lever.co/v0/postings/{token}?mode=json`

Both return a company's published postings as JSON, including the full description, so there was no HTML scraping and no API key. Companies use these feeds to power their own careers pages, which is the same published information any job seeker can see.

**Boards.** [boards.csv](boards.csv) lists the 29 tech and health tech company boards I planned on. Four of them (Oscar Health, Clover Health, Included Health, and Lyra Health) were never added to the daily collector, so the analysis covers 25 boards: 22 on Greenhouse and 3 on Lever.

**Collection.** The postings come from my own daily collector, [job-market](https://github.com/Jonah-Schwartz521/job-market), which runs on a cron job on a small cloud server every morning at 06:34 UTC. It fetches each board once a day, spaces requests at least a second apart per host, retries up to three times with backoff on errors, and writes into an append-only SQLite database with one row per posting and the first and last time it was seen. A posting is only marked closed after a successful fetch stops returning it, so a failed request never makes a posting look closed. Between Oct 25 and Nov 29, 2026 the collector ran all 36 days, and every board was fetched successfully each day.

For the analysis I made a read-only snapshot of that database with SQLite's `.backup` command and read it in [analysis.ipynb](analysis.ipynb). The notebook keeps Greenhouse and Lever postings on the boards in `boards.csv` that were open at any point in the window (last seen on or after Oct 25 and first seen on or before Nov 29).

**Size.** The query returned 5,612 rows. After removing duplicate job IDs and postings with no description, 5,417 unique postings remained. Of those, 340 had a title in one of the three target roles. After dropping director, VP, and head-of titles, the final analysis set is **332 postings: 70 analyst, 80 data science, and 182 AI/ML**. A posting open for the whole window counts once.

**What's in the repo and what isn't.** The repo includes a 20-row sample ([data/sample_postings.csv](data/sample_postings.csv)) with descriptions cut to 300 characters, and a data dictionary ([data/README.md](data/README.md)). The database snapshot and the full cleaned CSV are gitignored. The snapshot is about 100 MB, some descriptions name recruiters or include their contact details, and the posting text belongs to the companies, so republishing thousands of full descriptions wouldn't be appropriate. Only aggregate counts and percentages are published.

## 3. Methods

**Cleaning.** For each posting I strip HTML from the description (Greenhouse double-escapes its HTML, so it gets unescaped twice), collapse whitespace, and replace anything that looks like an email address with `[email]` and anything that looks like a US phone number with `[phone]`. Names are never analyzed. I then keep one row per job ID, using a `gh_` or `lv_` prefix so IDs from the two sources can't collide.

**Role classification.** Each posting's role comes from its title, using regular expressions checked in a fixed order where the first match wins:

1. **AI/ML:** machine learning, `ml`, AI engineer, applied AI or applied scientist, LLM, deep learning, computer vision, NLP, or MLOps
2. **Data science:** "data scien"
3. **Analyst:** data analyst/analytics, "analytics", business intelligence, or BI analyst

Everything else is "other" and drops out. AI/ML goes first so a title like "Data Scientist, Machine Learning" lands in AI/ML. I then drop titles containing director, VP, vice president, or head of, since those are management roles whose postings describe a team's stack more than the person's own work.

**Tool matching.** I track 20 tools: SQL, Python, R, Excel, Tableau, Power BI, Looker, Spark, dbt, Airflow, Snowflake, Databricks, AWS, GCP, Azure, scikit-learn, PyTorch, TensorFlow, LLM frameworks (LangChain, LlamaIndex, Hugging Face, vLLM), and Docker/Kubernetes. Each tool has a word-boundary regex, matched case-insensitively except for R, which has to be a capital standalone R not followed by `&` or `-` (to skip "R&D"). A posting counts once per tool no matter how many times the tool is mentioned. Before trusting the patterns, the notebook prints a random sample of titles per role and the text around several matches so I could check them by eye (section 5b of the notebook).

**Measures.**

- **Share:** for each role, the percent of that role's postings that mention a tool. I use shares instead of counts because the roles are different sizes (182 AI/ML postings versus 70 analyst).
- **Core stack:** the tools mentioned in at least 20% of a role's postings.
- **Jaccard similarity** between two roles' core stacks: shared tools divided by all tools in either stack. It answers "how many of the important tools do these roles have in common?"
- **Cosine similarity** between two roles' full 20-tool share vectors. It uses every tool and doesn't depend on the 20% cutoff, so it's a check on the Jaccard result.

**Changes from the proposal.** A few things changed after the proposal, and I want to be upfront about them:

- **Daily instead of weekly.** I planned six weekly Sunday snapshots. My collector was already running daily, so I used its full record instead. This catches postings that opened and closed between Sundays, and the counting rule (each job ID once) stays the same.
- **25 boards instead of 30.** The proposal counted 30 boards (24 Greenhouse, 6 Lever). 29 ended up in `boards.csv`, and 25 of those were actually collected.
- **Bar chart instead of heatmap.** A grouped bar chart made it easier to compare the three roles on each tool than a three-column heatmap.
- **Core stack by a 20% cutoff instead of a top-15 list.** With only 20 tools tracked, a top-15 list would include tools almost no posting mentions and push every Jaccard score toward 1. A share cutoff keeps the "core" meaningful. I added cosine similarity so the overlap result doesn't hinge on one cutoff.

## 4. Findings

![Share of postings mentioning each tool, by role](figures/tool_share_by_role.png)

**Figure 1.** Percent of analyst (n=70), data science (n=80), and AI/ML (n=182) postings that mention each tool, from 332 postings open on 25 Greenhouse and Lever company job boards between Oct 25 and Nov 29, 2026. Tools shown if at least 10% of one role's postings mention them.

**Table 1.** Share of postings mentioning each tool, by role (%).

| Tool | Analyst (n=70) | Data science (n=80) | AI/ML (n=182) |
|---|---:|---:|---:|
| SQL | 85.7 | 92.5 | 23.1 |
| Python | 62.9 | 91.2 | 49.5 |
| Looker | 27.1 | 10.0 | 1.1 |
| dbt | 25.7 | 11.2 | 0.0 |
| Tableau | 24.3 | 8.8 | 0.5 |
| Snowflake | 22.9 | 10.0 | 7.1 |
| R | 14.3 | 53.8 | 0.0 |
| Spark | 12.9 | 23.8 | 31.3 |
| GCP | 11.4 | 11.2 | 18.7 |
| Airflow | 11.4 | 6.2 | 11.5 |
| Databricks | 10.0 | 8.8 | 13.7 |
| Excel | 7.1 | 10.0 | 13.2 |
| Power BI | 7.1 | 0.0 | 0.0 |
| AWS | 7.1 | 1.2 | 19.2 |
| Azure | 7.1 | 0.0 | 8.8 |
| Docker/K8s | 4.3 | 0.0 | 9.3 |
| scikit-learn | 1.4 | 5.0 | 8.2 |
| PyTorch | 0.0 | 5.0 | 34.6 |
| TensorFlow | 0.0 | 3.8 | 21.4 |
| LLM frameworks | 0.0 | 0.0 | 14.3 |

**Finding 1: SQL splits the roles.** SQL is close to universal for analyst (85.7%) and data science (92.5%) postings but appears in only 23.1% of AI/ML postings. This was the biggest gap in the whole table, and it was one of my three "surprise" conditions: I said SQL in fewer than half of AI/ML postings would surprise me, and it came in under a quarter.

**Finding 2: Python is the most common tool overall, but not universal.** Across all 332 postings, Python is mentioned in 207 and SQL in 176, more than any other tool. By role, Python is near-universal for data science (91.2%), but appears in 62.9% of analyst postings and only 49.5% of AI/ML postings. Both of those went against my expectations. I expected Python in under half of analyst postings and close to all AI/ML postings. The AI/ML number is the more surprising one, and I think two things explain part of it. First, many ML engineering postings seem to take Python for granted and list frameworks (PyTorch, Spark) instead. Second, my title rules put some non-coding roles in AI/ML. For example, "Staff Technical Product Manager, Ads ML Platform" matches the `ml` pattern. So I read 49.5% as a floor for engineering-focused AI/ML postings, not an exact value.

**Finding 3: Each role has its own signature tools.**

- **Analyst:** BI and modern data stack tools. Looker (27.1%), dbt (25.7%), Tableau (24.3%), and Snowflake (22.9%) are all in the analyst core stack and much rarer elsewhere. dbt and Tableau barely appear in AI/ML postings (0.0% and 0.5%). Power BI is analyst-only but rare (7.1%), probably because these are mostly tech companies that lean toward Looker and Tableau.
- **Data science:** R. It appears in 53.8% of data science postings, 14.3% of analyst postings, and none of the AI/ML postings. Data science is the only role where R is in the core.
- **AI/ML:** deep learning frameworks and infrastructure. PyTorch (34.6%), Spark (31.3%), and TensorFlow (21.4%) are in the AI/ML core. AWS (19.2%) and GCP (18.7%) are also highest here, and Docker/Kubernetes (9.3%) only really shows up in AI/ML. LLM frameworks appear in 14.3% of AI/ML postings and 0% of analyst and data science postings.

**Finding 4: The overlap answer depends on how you measure it, but one pair is always the most different.**

**Table 2.** Core stacks (tools in at least 20% of a role's postings).

| Role | Core stack |
|---|---|
| Analyst | Looker, Python, SQL, Snowflake, Tableau, dbt |
| Data science | Python, R, SQL, Spark |
| AI/ML | PyTorch, Python, SQL, Spark, TensorFlow |

**Table 3.** Overlap between role pairs.

| Pair | Jaccard (core stacks) | Cosine (all 20 shares) | Shared core tools |
|---|---:|---:|---|
| Analyst vs data science | 0.25 | 0.91 | Python, SQL |
| Analyst vs AI/ML | 0.22 | 0.63 | Python, SQL |
| Data science vs AI/ML | 0.50 | 0.67 | Python, SQL, Spark |

By core stacks, data science and AI/ML overlap the most (Jaccard 0.50, sharing Python, SQL, and Spark). By full share vectors, analyst and data science are by far the closest (cosine 0.91), because both are dominated by very high SQL and Python shares, and cosine weights the big shares most. These two measures answer slightly different questions. Jaccard asks "do these roles list the same set of important tools?", and cosine asks "do these roles put their weight on the same tools?" Analyst and data science put almost all their weight on the same two tools but differ in the rest of their core. Data science and AI/ML share more core tools but weight them very differently (SQL is 92.5% versus 23.1%).

Both measures agree on two things. Analyst versus AI/ML is the least similar pair (lowest Jaccard at 0.22 and lowest cosine at 0.63), and Python plus SQL is the only core shared by all three roles.

**Checking my expectations.**

| Expectation from the proposal | Result |
|---|---|
| SQL in most postings for all three roles | No. True for analyst and data science, but only 23.1% of AI/ML |
| Tableau and Power BI concentrated in analyst postings | Yes, though Power BI is rare (7.1%) |
| Python near-universal for data science and AI, under half of analyst | Partly. Data science 91.2%, but AI/ML 49.5% and analyst 62.9% |
| LLM frameworks almost only in AI/ML | Yes. 14.3% of AI/ML, 0% elsewhere |
| Cloud platforms everywhere at similar rates | No. All under 20%, and highest in AI/ML |
| Surprise: LLM tooling in more than 10% of analyst postings | Didn't happen (0%) |
| Surprise: data science and AI/ML stacks overlap almost completely | Didn't happen (Jaccard 0.50, cosine 0.67) |
| Surprise: SQL in fewer than half of AI/ML postings | Happened (23.1%) |

## 5. Limitations

**Title-based roles are noisy.** The spot-check in the notebook shows the "analytics" rule pulls in more than data analysts: the random sample of 10 analyst titles includes two "Staff Analytics Engineer" postings, an "Internal Audit Data Analytics Lead," a "Senior Marketing Analytics Manager," and a "Principal Privacy Biostatistician - Risk Analytics." Analytics engineers in particular probably explain some of the analyst dbt and Snowflake share. On the AI/ML side, `ml` catches product managers and managers of ML teams ("Machine Learning Manager, Feed Ecosystems"). So "analyst" here means "analytics-titled role," and AI/ML includes some non-engineering roles.

**A mention isn't a requirement.** Keyword matching counts any mention, whether it's a hard requirement, a "nice to have," or a line about the team's stack. It also can't catch tools that are implied rather than named, which is one reason Python may be undercounted in AI/ML.

**Some patterns have known errors.** The spot-check shows the Excel pattern still matches the verb "excel" in diversity boilerplate ("where everyone can excel"), so Excel shares are too high. Excel is under 20% for every role, so this doesn't change any core stack or Jaccard score, but I wouldn't trust the Excel row in Table 1. The LLM frameworks pattern only covers LangChain, LlamaIndex, Hugging Face, and vLLM. It misses things like LangGraph, DSPy, and direct OpenAI or Anthropic API use, which my proposal had planned to include, so 14.3% is a lower bound for LLM tooling in AI/ML postings.

**Small groups.** With 70 analyst postings, a single posting moves an analyst share by about 1.4 percentage points, so differences of a few points between roles aren't meaningful. The core stack cutoff makes this worse at the edges: SQL makes the AI/ML core at 23.1% and Spark makes the data science core at 23.8%, both only a few postings above the 20% line. A slightly different sample could change the Jaccard scores, which is part of why I also report cosine.

**Narrow sample.** This is 25 companies, mostly tech and health tech, that use Greenhouse or Lever. Large employers that use other systems (Workday, for example) aren't included, and neither are non-tech industries where many analyst jobs are. Many titles are senior or staff level. I also didn't weight by company, so a company with many open ML roles pulls the AI/ML numbers toward its own stack. The results describe these boards, not the whole job market.

**Postings aren't hires.** A posting can stay open for a long time (one Stripe posting in the proposal sample had been open since 2023), and some postings are evergreen pipelines rather than one job. Counting each posting once means long-running postings count the same as ones that filled in a week.

**Short window.** Five weeks in October and November is one slice of a hiring cycle. Tool demand, especially for LLM tooling, may look different in a few months.

## 6. Ethics

**Terms and robots.txt.** Both APIs are documented, public, and require no key to read published postings. Greenhouse describes its Job Board API as a feed for building careers pages, and Lever's documentation describes its Postings API the same way. The only Lever rate limit I found applies to application submissions, which I never make. I checked both hosts' robots.txt with Python's `urllib.robotparser` on Oct 25, and it allowed the API paths I use. The collector makes one request per board per day (about 25 requests a day), spaced at least a second apart per host, and backs off on errors.

**User-Agent.** My proposal-stage collector ([collect.py](collect.py)) sends a User-Agent that names the project and gives my contact info. The daily collector that produced the analysis data did not. It sent the default `python-requests` User-Agent for the whole Oct 25 to Nov 29 window, which was an oversight on my part. Volume was very low and the endpoints are meant for public use, but board owners couldn't tell who was calling. On Dec 7 I fixed the daily collector to send an identifying User-Agent with a link to the project repo.

**Personal information.** Postings describe jobs, not people, but some descriptions include a recruiter's name, email, or phone number. The notebook replaces emails and phone numbers before any analysis, never uses names, and the repo only includes a short, truncated sample. Everything in this report is aggregated to role-level percentages.

## 7. Conclusion

In these 332 postings, the "learn Python and SQL" advice holds up as the shared foundation: Python and SQL are the only tools in all three roles' core stacks. But the roles aren't interchangeable past that point. Analyst postings add BI and modern data stack tools (Looker, dbt, Tableau, Snowflake). Data science postings add R and some Spark. AI/ML postings move away from SQL (23.1% versus over 85% for the other two) and toward PyTorch, Spark, TensorFlow, cloud platforms, and LLM frameworks. Analyst and AI/ML are the most different pair by both overlap measures.

For a student, the practical takeaway is to treat Python and SQL as the base for any of these paths, then specialize based on the target role. Someone aiming at analyst work gets more out of a BI tool and dbt than PyTorch, and someone aiming at ML engineering should expect SQL to matter less and deep learning frameworks and distributed computing to matter more. Data science sits in between, closest to analyst in how much it leans on Python and SQL, and closest to AI/ML in which core tools it names.

These results come from a small, tech-heavy sample with noisy title rules, so they're best read as a direction, not exact percentages. The clearest next steps would be a stricter role classifier (separating analytics engineers, and keeping product and management titles out of AI/ML), a fixed Excel pattern and a wider LLM tooling pattern, more boards outside tech, and a longer collection window. My collector is still running daily, so the window part is already underway.

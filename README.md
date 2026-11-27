Hi, I'm Paweł Nowak, Senior Data Analyst based in Poland.

I've been working with SQL and data since 2019, and since 2020 at Stileo and Glami. Today I run the group's data warehouse: Keboola and Snowflake, around 440 components, 13 markets, about 100 SQL transformations, reporting in Tableau and Holistics. I own the daily production pipeline, from MySQL and GA4 extraction to revenue and marketing reports, including data quality and cost.

Currently I'm leading the migration of that warehouse to Google Cloud (BigQuery, Dataform, Cloud Run).

The part I like most is making the numbers on a dashboard match what really happened in the database. Data validation, table dependency maps, audits of where pipeline time and cost actually go. Also GA4 and Google Tag Manager, from tracking setup to spotting bot traffic.

Most of my code is private, either because it belongs to an employer or because it's a product. Chilli is the exception: it's open source, so you can read all of it. Below is what I build and how, with links to the things that are live.

## Things I've built

**Chilli** - a free, open-source knowledge base anyone can host: one button sends whatever is on your phone or browser screen to your own server, and your AI assistant (Claude, Cursor or any MCP client) can search it later. Bring your own model (Anthropic, OpenAI-compatible or local via Ollama) and your own server; no accounts, no hosted version. Built with FastAPI, Postgres with pgvector, plain SQL with no ORM and hybrid full-text and semantic search. Every save is rated 1-10 against your projects, so the right find comes back when you need it.
https://github.com/pawelmnowak1990-Now4czek/chilli

**TagVitals** - free GA4 and Google Tag Manager audit. You enter a URL and get a score from 0 to 100 with a list of what's broken and how to fix it. Every audit teaches me something about where bad data comes from before it reaches a warehouse.
https://tagvitals.com

**Butterfly** - a window manager for macOS that lays all your windows out on one scrolling strip. Almost finished.
https://butterflyformac.com

**NapiszCV** - a CV builder in Polish and English.
https://napiszcv.pl

**Job screening and morning briefing** - my personal assistant, Python + Claude Code. Every morning it builds a short briefing from my tasks (a YAML file is the source of truth, Apple Reminders is a synced copy), project status read from handoff notes, and my calendar. Part of it is a job-offer screening pipeline:

- pulls offers from three Polish job boards (Pracuj, NoFluffJobs, theprotocol)
- normalizes salary ranges to one monthly net B2B figure, across contract types and currencies
- scores each offer 0-100 with a weighted rubric (role, tech stack, remote/office, salary, language, seniority) kept in a config file
- remembers what was already shown or rejected, so nothing comes back twice
- writes every rejection with a one-line reason, so I can audit the filter
- 150+ pytest tests

The language model only runs the CLI and reports errors. It never scores an offer. Deterministic code does the scoring, so the same offer always gets the same result and I can test it. That's the rule I care about most in this project. A small piece of the hard-reject logic (identifiers are in Polish, comments added for this page):

```python
odrzucona = None  # rejection reason, None = offer is shown
zakazane = next((r for r in p.role_nie if _zawiera(tytul, r.casefold())), None)  # excluded role words
if zakazane:
    odrzucona = f"rola: {zakazane}"
elif do_pln is not None and not tylko_od and do_pln < p.prog_pln_netto:
    # top of the range below my threshold; an offer with only a lower bound ("from X") is never rejected on salary
    kwota = f"{round(do_pln):,}".replace(",", " ")
    odrzucona = f"widełki: {kwota} PLN netto B2B poniżej progu"
elif punkty < p.prog_oceny:
    odrzucona = f"ocena {punkty} < {p.prog_oceny}: {', '.join(haczyk) or 'za mało dopasowań'}"
```

## How I work with AI

I use Claude Code with MCP servers connected to the tools I work with every day: Keboola, Tableau, GA4 and BigQuery. I run my own agents and scheduled routines for repeatable work, like the morning briefing above. I don't trust a result until something independent has checked it, a test, a second query or a separate review.

What interests me more and more is preparing data for AI: a semantic layer with described metrics and definitions that an agent or a language model can use without guessing.

## More

Blog and tools: https://pawelnowakecommerce.com

LinkedIn: https://www.linkedin.com/in/pawel-michal-nowak/

Email: pawel.m.nowak1990@gmail.com

# PubMed Search Builder

Turn a research topic into a clear, tested PubMed search and an optional recurring alert.

By [Dr Alfie Gordon](https://dralfiegordon.com).

## What it does

- Interviews you about your topic, population, outcomes and purpose.
- Builds concept blocks, synonyms and field-tagged Boolean queries.
- Tests live counts and representative papers, then refines the search with you.
- Defines a results table with PMID-based deduplication.
- Prepares or schedules recurring scans when your environment supports them and you request one.

## Use it

Download this repository and place its folder at `.agents/skills/pubmed-search-builder/` in your Codex project. `SKILL.md` should sit directly inside that folder.

Then ask:

> Use $pubmed-search-builder to help me track research on recovery in endurance athletes. Build and test the search with me before setting up any alerts.

The full workflow is in [SKILL.md](SKILL.md). This is a text-based agent skill, not a standalone application. Live testing needs access to PubMed through a suitable tool or browser. Storage integrations and scheduling are optional and depend on your environment. Installing the skill does not connect accounts or create a schedule.

## Privacy and account access

No API keys, passwords, cookies, account configuration or personal research data are bundled. If a service requires authentication, connect it through your agent application's normal authorised flow. Never paste credentials into this repository or an issue.

Keep identifiable patient/client information out of search queries. Keep private queries, exported results and credentials outside this public repository. The included ignore rules help prevent accidental additions; they are not a secret scanner and do not remove previously committed files.

## Search quality

A recurring scan helps you discover papers; it does not establish evidence quality or replace a comprehensive systematic review. Counts and coverage must be checked live. Blank metadata stays labelled as unavailable rather than guessed. Validate important searches against known relevant papers.

The workflow references the [PubMed User Guide](https://pubmed.ncbi.nlm.nih.gov/help/) for current search behaviour and the [MeSH Browser](https://meshb.nlm.nih.gov/) for verified headings.

## Release status

The supplied instructions have been reviewed and packaged for sharing. This release has no executable scripts or scheduled tasks. A complete live interview-and-alert workflow has not been tested as part of packaging.

## Licence

[MIT](LICENSE).

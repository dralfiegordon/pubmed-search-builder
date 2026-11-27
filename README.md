# PubMed Search Builder

![ PubMed Search Builder — Dr Alfie Gordon](assets/promo/cover.jpg)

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

For a guided start, ask:

> Use $pubmed-search-builder and walk me through getting started.

You’ll receive a short **“Hey, Alfie here”** welcome from the creator, an explanation of what you’ll have at the end, and one opening question about your research interest. Your assistant then guides you through building and refining the search one question at a time. No knowledge of search syntax is expected. See the [onboarding experience](references/onboarding.md).

The welcome starts when you use the skill, not automatically upon installation. You can skip it, bring an existing query, or stop with the query without setting up storage or alerts.

If you already have a topic, ask:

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

## Connect with Alfie

[Connect with me on LinkedIn](https://www.linkedin.com/in/alfiegordon/) if you find the skill useful or want to share what you’re researching. Connecting is optional; no research topics or usage information are reported to the creator.

## Licence

[MIT](LICENSE).

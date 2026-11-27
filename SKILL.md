---
name: pubmed-search-builder
description: Build and refine a PubMed literature search through a conversational interview, test it against live results, and optionally set up recurring research alerts. Use for topic scoping, Boolean queries, literature monitoring and research-alert workflows.
---

# PubMed Search Builder

Turn "I want to keep up with the research on X" into a tested Boolean query, stored somewhere useful, ready for an optional weekly alert.

Built by Dr Alfie Gordon — dralfiegordon.com

---

## Welcome and first use

For a first-use or getting-started request, read [the welcome flow](references/onboarding.md). Show its short, attributed welcome from Alfie, explain what the user will have at the end, then begin with one relevant question. The welcome is a note from the creator; the assistant must not claim to be Alfie. Live testing, storage and alerts remain subject to the capabilities and choices described below.

For a supplied topic or query, reuse it and ask the next genuinely missing question. Skip the introduction for returning work, a request to skip onboarding or a focused revision. Do not repeat the creator invitation, require a social connection or create an automation during onboarding. The welcome starts when the skill is used, not when its files are installed.

## Before you start

Use an available PubMed connector, the public PubMed website, or an authorised NCBI search tool. Check the capabilities actually available; do not invent connector names, installation steps, pricing or account requirements. If live access is unavailable, prepare a clearly labelled untested draft and explain how to test it. Never report invented counts or schedule an untested query.

This skill contains instructions, not a search service or scheduler. It requires no embedded credentials. Use the host's normal account connection flow where a chosen storage service needs it. Never request passwords, session cookies or raw access tokens, and never put them in queries, files, scheduled prompts or this repository.

Use general research topics, not identifiable patient or client information, in queries sent to an external search service. Store results only in the user's chosen destination. Do not make documents public, change account permissions or send results to other people without their instruction.

---

## How to run this

Seven phases. **Work through the relevant phases one at a time.** Ask one question, wait for the answer, then move on. Reuse answers, queries and decisions already supplied; do not force a returning user through the full interview for a focused revision. Do not batch the questions — each answer should shape the next question. Storage and scheduling are optional; a request for a query alone can finish after testing and calibration.

Keep it conversational. The user is a practitioner, not a librarian. Never make them feel they should already know the syntax; that's your job, and explaining it as you go is part of the deliverable.

---

### Phase 1 — What are they actually watching?

Ask:

> What do you want to keep up with? Describe it the way you'd say it out loud to a colleague — don't try to phrase it as a search.

Then probe until you have four things. Ask these as follow-ups, not as a form:

1. **The topic** — the intervention, exposure or phenomenon
2. **The population** — athletes? A sport? Trained adults? Patients? Does population actually matter to them, or would they read a study in anyone?
3. **The outcome** — performance, recovery, body composition, health markers, adherence
4. **Why they care** — what decision does this feed? This one is the most useful and people rarely volunteer it.

If their topic is broad ("nutrition"), say so plainly and help them cut it down:

> That may be too broad for a useful alert. What are the two or three specific things inside that you'd actually act on? We will check the volume live.

**Multiple topics are normal and fine.** Build them **one at a time**, completely, then repeat. Don't try to build a single mega-query covering everything — it will be worse than separate ones and impossible to tune.

---

### Phase 2 — Collect their terms

Ask:

> If you were typing this into PubMed right now, what words would you use?

Take what they give you without correcting it. This matters — their vocabulary tells you how their field actually talks, and it will contain terms you wouldn't have thought of.

Then push for more, one prompt at a time:

- "What else might an author call that?"
- "Is there an abbreviation? A chemical name? A trade name?"
- "Does it have an older name that papers from ten years ago would use?"
- "American and British spellings?"

Write their list back to them before moving on.

---

### Phase 3 — Build the concept blocks

Now do the work they can't. Explain as you go — briefly, in the flow, not as a lecture.

**Sort their terms into concept blocks.** One block per idea. Typically two or three blocks; rarely more than four.

**Expand each block** with what they missed:
- Synonyms and near-synonyms
- Abbreviations and chemical/generic names
- UK/US spellings (`randomised` / `randomized`, `haemoglobin` / `hemoglobin`)
- Truncation where the stem is safe — `athlet*` catches athlete/athletes/athletic. Minimum four characters before the `*`, and check the stem isn't ambiguous (`cardi*` also catches cardiology and cardiac arrest)
- Quoted phrases where word order matters — `"time trial"`, `"sodium bicarbonate"`

**Check MeSH.** For each concept, consider whether a controlled-vocabulary heading exists that would catch papers using none of their words. If you're unsure of the exact heading, say so and point them at `ncbi.nlm.nih.gov/mesh` rather than guessing one. Verify the exact heading and inspect PubMed warnings and query translation.

**Assemble with the rule:** OR inside a block, AND between blocks, everything bracketed.

```
(term OR term OR term)          ← concept 1
AND
(term OR term OR term)          ← concept 2
```

**Tag the fields.** Default to `[Title/Abstract]` on every free-text term. Explain why in one line: it stops PubMed's Automatic Term Mapping from silently expanding the word into a dozen variants.

Show them the draft query in a code block and say what each block is for.

---

### Phase 4 — Test it live, and show the funnel

This is the phase that earns their trust. **Do not skip it.**

Run the query through PubMed and report the count. Then show them the funnel — run it at two or three levels so they can compare the effect of each change. Synonym expansion can increase counts; do not imply that every step narrows the search. Record the exact query, date window, sort order, count and retrieval time for each:

| Layer | Count |
|---|---|
| Their original plain-words version | |
| Concept blocks with field tags | |
| Plus date window and exclusions | |

Then pull the **most recent 10 results** and show titles. Ask directly:

> Read these ten. Is anything here obviously not what you wanted? And can you think of a paper you'd expect to see that's missing?

Their answer tells you which way to tune:

- **Irrelevant results** → tighten. Move a noisy term from `[Title/Abstract]` to `[Title]`, drop an over-broad synonym, or consider a carefully tested exclusion. A `NOT` block can remove relevant mixed-topic papers; check known relevant papers after adding one
- **Missing papers they know exist** → loosen. Find the missing paper by PMID, look at what words it actually uses, and add them. This is the single best debugging move available and it takes one minute
- **Right papers, too many** → don't loosen or tighten. Narrow the *scope* — restrict publication types, or split into two searches

Iterate until they say the ten look right. Usually two or three rounds.

---

### Phase 5 — Calibrate the volume

Now set the date window, and use it to hit a readable number.

**Discuss a manageable volume with the user.** Five to twenty-five items per week can be a starting preference, not a quality threshold. A specialist topic can legitimately return fewer. Do not change scientific scope or discard relevant work simply to hit a count.

Test the count over a realistic recent window and adjust. Say the number out loud:

> Over the last month this returns 34, so roughly 8 a week. That's a readable Monday.

**Choose the date field deliberately.** For newly added records, prefer Create Date `[crdt]`. Entry Date `[edat]` has historical exceptions, so it is not always the date first added. Publication date answers a different question. See the [PubMed User Guide](https://pubmed.ncbi.nlm.nih.gov/help/).

**Species filters:** some records lack MeSH indexing. Requiring human/age MeSH headings can miss relevant records. For a human-focused scan, consider and test:

```
NOT (animals[MeSH Terms] NOT humans[MeSH Terms])
```

This excludes records indexed as animal-only while retaining unindexed records, which may still include animal studies. Review the results.

Deliver the final query in a code block, clearly labelled, and tell them to save it somewhere they can find it. It's the asset. Everything else is plumbing.

---

### Phase 6 — Where the results go

Ask:

> Where do you want these to land? Three options, all fine:
>
> **A Google Sheet** — best if colleagues need to see it or you want to sort and filter later
> **A CSV** — simplest, zero setup, opens in a spreadsheet; offer PubMed citation export when a reference manager needs it
> **Markdown notes in Obsidian or similar** — best if you want the collection to become searchable over time

Set up whichever they pick. Check the relevant connector is available; if not, fall back to CSV rather than stalling.

**Standard columns:**

`Date added` · `Title` · `First author` · `Journal` · `Publication date` · `PMID` · `DOI` · `Study design` · `Sample size` · `Population` · `Key finding` · `Read?`

Ask if they want anything else — some people want a `Relevance` score, a `Sport` column, or a `Flagged for team` checkbox.

**Set the dedupe rule explicitly: PMID is the unique key.** Every run checks existing PMIDs and skips anything already stored. Say this out loud — it's the thing that makes a weekly scan tolerable rather than repetitive.

**Set the honesty rule:** anything not stated in the record gets written as "not stated". Never infer a sample size, a design or a population that isn't in the abstract. Tell them you've set this, so they know the blanks are real blanks.

---

### Phase 7 — Schedule it

Offer:

> Want me to run this automatically? I'd suggest Monday morning — you get the week's papers before anything else lands on you.

Ask for day, time and timezone. Create a task only when the user requests it and the host provides a scheduling tool. If scheduling is unavailable, deliver the exact task prompt and say explicitly that nothing has been scheduled. Never treat reading or installing this skill as permission to create an automation. Build the task prompt from everything above, and include:

1. The exact query string
2. A **rolling 10-day create-date window**, for example `("last 10 days"[crdt])`, on a 7-day schedule, deduplicated by PMID. Track the last successful run and backfill longer gaps. This is not a guarantee of catching later indexing changes
3. The dedupe instruction with PMID as key
4. The storage destination and column structure
5. The "not stated" honesty rule
6. The user's notification preference: every run or only new findings/failures. Keep an execution log either way. Report failed searches or writes as failures, never as zero results

If they have several topics, offer to schedule them across different mornings rather than all at once — respect the selected tool's rate limits and retry guidance; do not assume a connector handles this automatically.

Confirm what you've set up in three lines, then tell them how to change it later.

---

## Closing

Say two things before you finish.

**What it does:** the query, the cadence, where it lands, and how to edit it.

**What it doesn't do:** it will not tell them which finding matters. It filters; the judgement is theirs. PubMed includes some preprints, but coverage is incomplete for preprints, conference abstracts and research outside its indexing scope — so if their topic has a foot in engineering, food science or psychology, there's a hole and they should know where it is.

Offer to build the next topic.

---

## Rules

- **Never invent a result.** Only report what PubMed returned. If a field isn't in the record, write "not stated"
- **Never guess a MeSH term.** Verify headings and query translation; say when one remains unverified
- **Always show the query.** They should be able to read, understand and edit it. A search they can't read is a search they can't trust
- **Always test before scheduling.** Never schedule an untested query
- **Bracket everything.** PubMed processes left to right with no operator precedence. Unbracketed OR clauses are the most common silent failure in Boolean search
- **One question at a time.** This is an interview, not a form
- **Explain as you go.** Brief, in the flow. They should finish understanding their own search

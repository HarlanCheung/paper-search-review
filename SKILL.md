---
name: paper-search-review
description: Use this skill when the user asks to search for, screen, collect, summarize, compare, or review academic papers or scholarly literature on a topic, claim, method, model, experiment, dataset, mechanism, theory, or research question, and wants a structured output such as an HTML report, BibTeX file, DOI CSV, metadata CSV, search log, or ranked paper list.
---

# Paper Search Review

## Activation

Use this skill only when the user explicitly invokes it with a skill command or equivalent direct instruction.

Valid explicit triggers include:

- `/skills paper-search-review`
- `/skill paper-search-review`
- `use paper-search-review skill`
- `使用 paper-search-review skill`
- `调用 paper-search-review`

Do not use this skill automatically for ordinary literature-search questions, ordinary paper-summary questions, or general academic questions. If this skill is loaded but the current user request did not explicitly invoke it, stop the structured workflow and either answer normally or ask whether the user wants to run the structured `paper-search-review` workflow.

## Core Principle: No Field-Specific Prompt Pollution

Keep the workflow discipline-neutral. Do not embed, assume, or reuse any fixed research field, research object, technical route, mechanism, method, dataset, or keyword unless it appears in the current user request or is discovered from verified search results during the current task.

Always follow these constraints:

- Do not hard-code field-specific keywords into prompts, queries, reports, or output files.
- Do not infer that the user wants a particular domain unless the current request says so.
- Do not assume the task is about any specific broad discipline.
- Do not use example keywords in real searches.
- Extract all research topics, keywords, synonyms, abbreviations, search strings, and screening criteria dynamically from the current user request.
- If placeholders are needed, use abstract placeholders such as `<research topic>`, `<method>`, `<mechanism>`, `<dataset>`, `<evidence type>`, or `<research object>`.
- If a source database is not well matched to the user topic, record the limitation in `search_log.md` and the HTML report instead of forcing conclusions from poorly matched results.

## Purpose

Use this skill to produce traceable, verifiable literature-search and literature-review artifacts. This is not a generic web-search workflow and not a loose narrative summary.

The workflow must:

- Parse the user's natural-language request into research topic, core concepts, synonyms, abbreviations, research object, methods, models, experiments, datasets, evidence types, time range, language preference, output requirements, and screening criteria.
- Construct multiple query families from those dynamic terms.
- Search only allowed academic sources unless the user explicitly requests additional sources.
- Deduplicate results, normalize metadata, and score every collected paper for relevance.
- Select high-relevance papers for deeper review according to the selected depth mode.
- Distinguish title-only, abstract-only, figure-level, full-text, and supplementary-material review bases.
- Generate a single-file HTML report in the current project directory.
- Export metadata and included-paper files in the current project directory.
- Export BibTeX when reliable metadata is available; otherwise export DOI and metadata CSV files.

## Resources

- Use `templates/paper_review_template.html` as the base structure for `paper_review_results.html`.
- Read `references/review_criteria.md` when deciding relevance scores, evidence type, inclusion/exclusion reasons, evidence strength, and reading order.
- Do not write output artifacts into the skill directory. Write all task outputs into the current project directory unless the user specifies another output directory.

## Review Depth Modes

Infer the review depth from the current prompt. If the user does not specify depth, use `standard`.

### fast

Use `fast` when the user asks for a quick search, quick scan, first-pass screening, or short report.

Requirements:

- Target time: within 10 minutes.
- Candidate scale: about 10-20 papers.
- Reading depth: title, abstract, keywords, visible metadata; optionally limited full-text details if quickly accessible.
- Output: quick HTML report.
- Mark whether each conclusion is based on `title only`, `title + abstract`, or `full text`.
- Use this mode for early direction checks, not comprehensive review.

### standard

Use `standard` when the user asks for a literature review, paper search, related-paper scan, or structured literature summary without specifying depth.

Requirements:

- Target time: within 30 minutes.
- Candidate scale: about 100 papers when sources support it.
- Reading depth:
  - Score all candidates at title, abstract, keyword, and metadata level when available.
  - Read abstracts and accessible text for high-relevance papers.
  - Focus-review the highest-relevance papers.
- Output: complete HTML report, `paper_metadata.csv`, `included_papers.csv`, and BibTeX or DOI CSV.
- Include cross-paper comparison and recommended reading order.

### deep

Use `deep` when the user explicitly asks for deep review, systematic searching, comprehensive coverage, research-design support, thesis or proposal groundwork, a review base, or a report/PPT literature foundation.

Requirements:

- Target time: 30-60 minutes.
- Candidate scale: about 200-400 papers when sources support it.
- Reading depth:
  - Collect metadata and score all candidates.
  - Read abstracts for medium- and high-relevance papers.
  - Read full text for the highest-relevance papers when accessible.
  - Do not claim full-text review for all candidates.
  - Explicitly separate `searched`, `deduplicated`, `title_screened`, `abstract_screened`, `full_text_screened`, and `included`.
- Output: deep HTML report, full metadata, all DOI/BibTeX data available, final included-paper list, and `search_log.md`.
- Summarize consensus, disagreement, evidence gaps, and next-search recommendations.

## Allowed Literature Sources

Default sources are limited to:

1. Google Scholar
2. PubMed
3. bioRxiv

Use additional academic sources only when the user explicitly requests them or provides source material. Acceptable added sources include academic indexes, preprint servers, metadata registries, publisher pages, journal pages, institutional repositories, or user-provided PDFs.

Source rules:

- Use Google Scholar for cross-disciplinary discovery, classic papers, citation-chain exploration, and broad scholarly search when access is practical and compliant.
- Use PubMed only when the topic fits its coverage. If it does not fit, record `database not well matched to topic`.
- Use bioRxiv only when the topic fits its preprint coverage. If it does not fit, record `database not well matched to topic`.
- If Google Scholar cannot be automated or accessed without violating access restrictions, do not scrape it. Record `manual/browser-based search required` and prefer accessible scholarly sources.
- Do not use blogs, marketing pages, encyclopedias, forums, or general webpages as substitutes for paper sources unless the user explicitly asks for them.

## Workflow

### Step 1: Parse the User Request

Extract, when present:

- `research topic`
- `core concepts`
- `research object`
- `method`
- `mechanism`
- `theory`
- `model`
- `experiment`
- `dataset`
- `evidence type`
- `time range`
- `language preference`
- `output requirement`
- `review depth mode`
- `screening criteria`

If the question is broad, split it into 2-5 subquestions and build separate query sets for each. If no language is specified, prioritize English-language literature. Add non-English search terms only when the user requests them or when the topic itself requires them.

Output language rule:

- Unless the user explicitly requests another report language, write the HTML report narrative, section headings, table labels, paper summaries, evidence map, consensus, gaps, and recommended reading order in Chinese.
- Keep bibliographic metadata in the original source language where accuracy matters, including paper titles, author names, journal/source names, DOI, PMID, URLs, and BibTeX fields.
- Do not translate paper titles as if they were official titles unless a verified translated title exists. If a user-facing title translation is useful, mark it as an informal translation.
- Search terms and query strings may be English, Chinese, or mixed according to the retrieval strategy; do not confuse query language with report language.

### Step 2: Generate Search Keywords

Dynamically generate:

- English core keywords
- Synonyms
- Abbreviations
- Related technical terms
- Broader terms
- Narrower terms
- Optional non-English keywords when requested or necessary
- Exclusion terms when needed

Use only terms from the current request or verified terms discovered during this task. Do not use field examples from this skill as search terms.

### Step 3: Construct Search Queries

Create and log at least these query families:

1. `precise query`: a focused query addressing the user's exact question.
2. `broad query`: a wider query to expand recall.
3. `mechanism/method/theory query`: a query focused on the relevant mechanism, method, theory, experiment, model, or dataset from the current task.
4. `source-tracing query`: add this when the user asks for the original source, first paper, original experiment, key figure, original method, or earliest evidence.

Record every query string in both `search_log.md` and the HTML report.

### Step 4: Search Databases

For each database and query, record:

- Database name
- Query string
- Search date
- Number of results inspected
- Access status
- Database-topic fit
- Notes on limitations

Never imply that a database was searched if it was inaccessible, unsuitable, or only partially inspected.

### Step 5: Deduplicate and Collect Metadata

Deduplicate using, in order when available:

- DOI
- Normalized title
- PMID
- Preprint DOI
- Author-year-title combination

For every retained record, collect as much metadata as can be verified:

- Title
- Authors
- Year
- Journal or preprint server
- DOI
- PMID
- URL
- Database source
- Abstract
- Paper type
- Topic tags derived from the current task
- Full-text accessibility
- Whether abstract was read
- Whether full text was read
- Relevance score
- Inclusion decision
- Exclusion reason if excluded
- Inclusion reason if included
- Review basis

### Step 6: Relevance Score Every Paper

Score every collected and deduplicated paper from 1 to 5:

- `5`: Directly answers the user question and contains primary data, original experiment, model, method, direct argument, dataset, or other direct evidence. Prioritize full-text review and inclusion.
- `4`: Highly relevant and covers an important part of the user question. At minimum read the abstract; prioritize full text when accessible.
- `3`: Background-relevant and useful for concepts, introduction, context, technical background, or broader interpretation. Include selectively.
- `2`: Indirectly related and usually too distant for the main report.
- `1`: Essentially unrelated; exclude.

Consider title match, abstract match, research object, method/model/experiment/data type, evidence directness, paper type, source quality, full-text access, and fit with the user's output goal. Show relevance scores in the HTML report and CSV files.

### Step 7: Track Screening and Inclusion

Preserve the full search and screening trail. Do not keep only final papers.

Use these stages:

- `searched`
- `deduplicated`
- `title_screened`
- `abstract_screened`
- `full_text_screened`
- `included`
- `excluded`

For excluded papers, record an `exclusion_reason` whenever possible. Use concise reasons such as `off topic`, `wrong method`, `wrong research object`, `review only, no primary evidence`, `duplicate`, `no abstract available`, `insufficient relevance`, `inaccessible full text`, or `database mismatch`.

### Step 8: Review High-Relevance Papers

For each included paper, record the review basis:

- `title only`
- `title + abstract`
- `abstract + figures`
- `full text`
- `full text + supplementary material`

For each included paper, summarize:

- Research question
- Context
- Methods
- Key experiments, data, models, or arguments
- Main findings
- Evidence strength
- Limitations
- Relation to the user's question
- Whether it should be read first
- Review basis

If full text was not accessed, write: `Review based on title/abstract only; full text not accessed.`

Do not convert abstract-level statements into full-text conclusions. Do not invent figure numbers, experimental details, authors, DOI, citation counts, journal names, or years. If information cannot be verified, write `unknown`, `not verified`, or `not accessible`.

## Evidence and Credibility Rules

Strictly enforce these rules:

- Every paper must be real and traceable.
- DOI, PMID, URL, year, and journal/source must be verified when reported.
- Do not fabricate references, citation counts, metadata, or findings.
- Do not treat search-result snippets as paper conclusions.
- Do not treat review-paper claims as primary evidence.
- Label conclusions from review papers as `review-level evidence`.
- Label conclusions from original studies as `primary evidence` when the source supports that classification.
- Present conflicting conclusions side by side.
- Mark missing direct evidence as `evidence gap`.
- Mark preprints as `preprint and not peer reviewed`.
- When asked to find support for a claim, also note contradictory evidence and limiting evidence if found.
- Mark all unverified information explicitly.

## Output Files

Generate outputs in the current project directory unless the user specifies another location.

Default files:

1. `paper_review_results.html`: single-file HTML report.
2. `paper_metadata.csv`: all collected and deduplicated paper metadata, including excluded papers.
3. `included_papers.csv`: papers included in the final report.
4. `searched_papers.bib` or `included_papers.bib`: BibTeX for all searched or included papers when reliable metadata is available.
5. `doi_list.csv`: create this when complete BibTeX cannot be generated reliably.
6. `search_log.md`: search strategy, keywords, databases, query strings, search dates, screening flow, access limitations, database fit, and query versions.

If the user asks only for HTML, still include search log and bibliography sections inside the HTML.

## Required CSV Fields

`paper_metadata.csv` must include at least:

- `record_id`
- `title`
- `authors`
- `year`
- `journal_or_source`
- `paper_type`
- `DOI`
- `PMID`
- `URL`
- `database_source`
- `query_id`
- `query_string`
- `abstract_available`
- `full_text_accessible`
- `abstract_read`
- `full_text_read`
- `review_basis`
- `relevance_score`
- `screening_stage`
- `inclusion_decision`
- `inclusion_reason`
- `exclusion_reason`
- `evidence_type`
- `notes`

`included_papers.csv` must include at least:

- `title`
- `authors`
- `year`
- `journal_or_source`
- `DOI`
- `URL`
- `relevance_score`
- `review_basis`
- `evidence_type`
- `research_question`
- `methods`
- `main_findings`
- `limitations`
- `relation_to_user_question`
- `reading_priority`

## HTML Report Requirements

Create `paper_review_results.html` as a single file with inline CSS and no external network resources. Use the provided template and fill every applicable section.

Unless the user explicitly requests another language, write the final HTML report in Chinese. Preserve paper metadata in its verified original form, and use Chinese explanations for analysis, evidence judgments, limitations, and recommendations.

Required sections:

1. Title: the user question or research topic.
2. Executive summary: 5-10 core findings.
3. Search strategy: databases, keywords, query strings, search date, and depth mode.
4. Keyword expansion: extracted keywords, synonyms, abbreviations, and expanded terms.
5. Screening workflow: searched, deduplicated, title/abstract screened, high relevance, full-text read, and included counts.
6. Relevance scoring table: candidate papers with scores and inclusion/exclusion reasons.
7. High-relevance paper cards: title, authors, year, source, DOI/PMID/URL, source database, score, review basis, evidence type, inclusion reason, research question, methods, findings, limitations, relation to user question, and reading priority.
8. Comparison table: research object, method/model/experiment, data type, key conclusion, evidence strength, and limitations.
9. Evidence map: categories that emerge from the current task only.
10. Consensus and disagreement.
11. Gaps and next searches.
12. Recommended reading order.
13. Bibliography or DOI list.
14. Search log.

Style requirements:

- Use a concise academic style.
- Use card-based layout for included papers.
- Support mixed-language text.
- Keep tables readable.
- Use visible badges for `preprint`, `abstract only`, `full text read`, `not verified`, and `database mismatch`.
- Do not use React, Vue, external CSS, external JavaScript, fonts, icons, or network resources.

## Final Response After a Review Task

After completing a literature-review task with this skill, reply with:

- Output file paths.
- User research topic.
- Review depth mode.
- Databases searched.
- Number of papers searched.
- Number of papers after deduplication.
- Number of papers included in the report.
- Number of full-text-read papers.
- Number of abstract-read papers.
- BibTeX or DOI CSV file path.
- Brief main conclusions.
- Remaining uncertainties.

Keep the final response concise and do not paste the whole report into chat.

## Skill Maintenance Self-Check

After creating or updating this skill, verify:

- `SKILL.md` has valid YAML front matter with the correct `name` and `description`.
- The description is specific to structured scholarly review outputs and does not imply generic webpage search.
- No fixed discipline, research object, technical route, or keyword is embedded.
- The workflow requires dynamic keyword extraction from the current user request.
- Default databases are Google Scholar, PubMed, and bioRxiv.
- Database mismatch must be logged instead of forcing conclusions.
- `fast`, `standard`, and `deep` modes are defined.
- Every collected paper must receive a relevance score.
- High-relevance papers receive deeper review.
- `inclusion_reason` and `exclusion_reason` are recorded.
- Fabricating papers, DOI, metadata, citation counts, and findings is forbidden.
- BibTeX or DOI/metadata CSV export is required.
- HTML output is written to the current project directory.
- The HTML module structure is explicit.
- The workflow remains suitable for literature reviews in any field.

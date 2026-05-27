# Review Criteria

Use this reference when scoring papers, assigning evidence types, deciding inclusion, summarizing papers, and recommending reading order. Keep all judgments grounded in the current user request and verified paper metadata.

## Relevance Scoring

Score every collected and deduplicated paper on a 1-5 scale.

`5` means the paper directly answers the user question and provides direct evidence, original data, a model, a method, a dataset, an experiment, a formal argument, or another primary contribution relevant to the task. These papers should usually be full-text reviewed when accessible and included in the report.

`4` means the paper is highly relevant and covers an important part of the user question. These papers should at least be abstract reviewed and should be prioritized for full-text review when accessible.

`3` means the paper is useful background for context, definitions, history, broader framing, or secondary understanding. Include selectively when it improves interpretation.

`2` means the paper is only indirectly related. It may share general concepts but does not materially answer the user question. Usually exclude from the report body.

`1` means the paper is essentially unrelated or mismatched. Exclude unless needed to document a false lead.

When assigning a score, consider:

- Match between title and user question.
- Match between abstract and user question.
- Whether the research object is the same as requested.
- Whether the method, mechanism, theory, model, experiment, or dataset matches the request.
- Whether the paper provides direct evidence or only background.
- Whether the paper is original research, a review, a method paper, a dataset paper, a preprint, or another type.
- Whether full text is accessible.
- Whether the paper helps the user's stated output goal.

## Paper Type

Classify paper type using verified metadata and article content.

- `original research`: Presents original evidence, analysis, data, experiment, model, formal result, fieldwork, measurement, or direct argument.
- `review`: Synthesizes existing literature without presenting the main claim as new primary evidence.
- `systematic review`: Uses an explicit search and screening protocol to synthesize prior work.
- `meta-analysis`: Quantitatively synthesizes results from multiple prior studies.
- `method paper`: Introduces, validates, benchmarks, or substantially specifies a method, tool, framework, protocol, or analytical approach.
- `dataset paper`: Describes, releases, validates, or benchmarks a dataset or data resource.
- `theory paper`: Develops or evaluates a theoretical account, conceptual framework, or formal model.
- `preprint`: Posted on a preprint server and not verified as peer reviewed unless a peer-reviewed version is found.
- `editorial/commentary`: Opinion, perspective, correspondence, or editorial material; do not treat as primary evidence unless the user explicitly asks for such material.
- `unknown`: Use when metadata or content is insufficient to classify confidently.

## Evidence Type

Use `primary evidence` when the paper itself provides direct evidence for a claim relevant to the user question.

Use `review-level evidence` when the paper summarizes or interprets evidence from other papers.

Use `method evidence` when the paper's main contribution is a method, benchmark, protocol, or analytical comparison.

Use `dataset evidence` when the paper's main contribution is data release, data characterization, or dataset validation.

Use `theoretical evidence` when the contribution is primarily conceptual, formal, or theoretical.

Use `preprint evidence` when the paper is a preprint and no peer-reviewed version has been verified.

If a paper has multiple roles, list the primary role first and mention secondary roles in notes.

## Evidence Strength

Evaluate evidence strength conservatively. Use the paper's actual design and available content, not the prestige of the venue alone.

Consider:

- Directness of evidence for the user's question.
- Alignment of research object, method, model, experiment, dataset, and outcome with the user's need.
- Transparency and completeness of methods.
- Sample size or scope where relevant to the current field.
- Quality of controls, comparisons, validation, or robustness checks where relevant.
- Whether claims are supported by reported results.
- Whether conclusions are replicated, contradicted, or only weakly supported by other included papers.
- Whether the paper is peer reviewed or a preprint.
- Whether the review basis is full text or abstract only.

Allowed labels:

- `strong`: Direct evidence, well-aligned design, adequate validation, and clear relevance.
- `moderate`: Relevant evidence with some limitations, indirectness, or incomplete validation.
- `limited`: Useful but indirect, narrow, preliminary, weakly validated, or abstract-only.
- `not assessable`: Evidence strength cannot be judged from accessible information.

## Reading Basis

Record the exact reading basis for every included paper:

- `title only`
- `title + abstract`
- `abstract + figures`
- `full text`
- `full text + supplementary material`

Do not imply more reading than actually occurred. If only the abstract was read, do not report details that require full text verification. If figures or supplementary material were not opened, do not cite figure-level or supplement-level details.

When full text is inaccessible, include this note in the paper card: `Review based on title/abstract only; full text not accessed.`

## Avoiding Fabrication

Never invent:

- Paper titles.
- Authors.
- Years.
- Journal or source names.
- DOI, PMID, URLs, or citation counts.
- Figure numbers.
- Experimental details.
- Dataset names.
- Methods not visible in verified metadata, abstract, or accessed full text.
- Findings not supported by the accessed text.

If a field cannot be verified, write `unknown`, `not verified`, or `not accessible`. Prefer incomplete but honest metadata over fabricated completeness.

## Full-Text Access Limitations

If full text is unavailable:

- Keep the paper if the title and abstract are sufficiently relevant.
- Set `full_text_accessible` to `false` or `not verified`.
- Set `full_text_read` to `false`.
- Set `review_basis` to the actual basis.
- Lower confidence in evidence strength when important details cannot be checked.
- State the limitation in the paper card and search log.

Do not exclude a highly relevant paper only because full text is inaccessible unless the user requires full-text-only evidence.

## Contradictory Conclusions

When included papers disagree:

- Present the conflicting conclusions side by side.
- State which evidence types support each conclusion.
- Note differences in research object, method, model, data type, study design, assumptions, or scope.
- Avoid forcing a single consensus if the evidence does not support one.
- Label unresolved conflict as `disagreement` or `evidence gap`.

If disagreement is only apparent because papers answer different subquestions, explain the scope difference.

## Exclusion Reasons

Record exclusion reasons in `paper_metadata.csv` whenever possible. Use concise, auditable labels:

- `off topic`
- `wrong method`
- `wrong research object`
- `wrong evidence type`
- `review only, no primary evidence`
- `duplicate`
- `no abstract available`
- `insufficient relevance`
- `inaccessible full text`
- `database mismatch`
- `outside requested time range`
- `language mismatch`
- `metadata not verifiable`
- `not a scholarly paper`

Use `duplicate` only after retaining the best metadata record for that paper.

## Query Versioning

Keep a query log that allows another reviewer to reproduce the search path.

For every query version, record:

- Query ID.
- Query family.
- Database.
- Query string.
- Date searched.
- Result count inspected.
- Filters applied.
- Access status.
- Database-topic fit.
- Reason the query was created or changed.
- Notes on limitations.

When refining terms during the search, create a new query ID instead of overwriting the old query. Record whether each new term came from the user request or from verified metadata discovered during the current task.

## Recommended Reading Order

Prioritize reading order using:

1. Highest relevance score.
2. Directness of evidence for the user question.
3. Full-text availability.
4. Evidence strength.
5. Whether the paper is original evidence, a key method, a core dataset, a high-quality synthesis, or an important source-tracing record.
6. Usefulness for understanding later papers.
7. Recency or historical priority only when relevant to the user's question.

For each recommended item, state why it appears in that position. Do not rank by citation count unless citation data has been verified and the user requested that criterion.

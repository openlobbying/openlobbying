# NER extraction results

`candidates.jsonl.gz` holds every entity-extraction candidate muckrake has made
for these datasets, with its review decision: composite names such as
"Tony Gallagher; Editor; Times, Ted Verity; Editor-in-Chief; Mail" split into
separate people and organisations. `release-build` and `load` apply the approved
ones.

LLM extraction is paid, so the results are kept here and never re-queried.
Restore them into a fresh working database before extracting anything new:

```bash
uv run muckrake ner-import ner/candidates.jsonl.gz
uv run muckrake ner-extract <dataset> --extractor llm --workers 32   # only new texts are sent
uv run muckrake ner-review --auto                                    # or review on screen
uv run muckrake ner-export ner/candidates.jsonl.gz                   # then commit
```

Import never overwrites a decision already in the database. Decisions made in
the review screen take precedence over `--auto`, which only decides pending
candidates.

Every decision records its reviewer, and the name gives its kind: `muckrake/auto`
is automatic, `model:<name>` a model, anything else a person
([decision 0012](https://github.com/openlobbying/docs/blob/main/architecture/decisions/0012-ner-review-kinds-and-rules.md)).
Name yourself with `--reviewer NAME` (or `MUCKRAKE_REVIEWER`); it defaults to
your login name.

To measure how often `--auto` is right, review a random sample of its decisions:

```bash
uv run muckrake ner-review --sample 1000 --reviewer NAME             # approved splits
uv run muckrake ner-review --sample 200 --rejected --reviewer NAME   # names left whole
```

Running the same command again resumes the sample, and each run ends with its
counts, split by reviewer and per entity.

Contents as of 29 Nov 2026: 38,320 candidates extracted with
`anthropic:claude-haiku-5-5` for ingest 4, 37,402 approved splits and 918
rejected because the extraction only repeated the source text. 1,000 approved
splits were checked on 27 Nov 2026, by Claude (970) and Warren (30): 77.3% were
right as they were, and 97.6% of their entities. 226 were corrected and 1
rejected.

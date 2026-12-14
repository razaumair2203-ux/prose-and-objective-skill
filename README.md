# Prose and Objective Skill

Can a reader tell what you contributed, why it matters and how to check it? This Codex skill reviews research writing from a single opening paragraph to a manuscript and its companion files. Invoke it with `$prose-and-objective-skill`.

The skill distinguishes necessary corrections, useful improvements, optional preferences and unresolved questions. It includes a Python helper for frozen source records, exact edit spans, evidence locators and scratch staging. The helper checks edit integrity; it cannot establish scientific truth or prose quality.

For a paragraph, ask for the smallest useful edit. For a revision, supply the approved baseline so the reviewer can catch a lost contribution as well as an exaggerated claim. For a release, include the files a reader will receive. On repeat reviews, identify any change in meaning and stop when only stylistic alternatives remain. The optional guard can preserve identifiers and flag checks recorded against an earlier proposal.

## Install

Clone this repository into your Codex skills directory, using the folder name `prose-and-objective-skill`. For an installation that uses `~/.codex/skills`:

```sh
git clone https://github.com/razaumair2203-ux/prose-and-objective-skill.git ~/.codex/skills/prose-and-objective-skill
```

Upgrading from `prose-objective-audit`? Preserve any local changes. For a Git checkout, rename the folder to `prose-and-objective-skill`, update its remote to the URL above and use `git pull --ff-only`. For a copied installation, replace the old skill with one copy of the new version. Update saved invocations.

The skill has no required model API or third-party Python dependencies. Its optional helper requires **Python 3.12 or later**. Reading and rebuilding PDF, Word or LaTeX documents requires the appropriate tools in your environment.

## Use

Invoke `$prose-and-objective-skill` and give it the reader, document objective, source of record and available evidence. Say whether you want proposals or applied edits. For example:

> Use $prose-and-objective-skill to audit this report for a technical reader. Check the argument and numerical claims against the supplied tables. Propose exact edits, retain sound wording, and state what you could not verify.

An audit request defaults to proposals. It does not authorize publication or external messages. Independent review is proportionate to the task and applicable project requirements; multiple models are not required for ordinary editing.

Read [SKILL.md](SKILL.md) for the workflow and [the record contract](references/records.md) before using the helper. Run the following from the document's project root, replacing `SKILL_DIR` with this repository's absolute path:

```text
python SKILL_DIR/scripts/audit_guard.py snapshot --root . --files report.md --evidence facts.txt --out WORK/audit/snapshot.json
python SKILL_DIR/scripts/audit_guard.py check --root . --snapshot WORK/audit/snapshot.json --record WORK/audit/review.json
python SKILL_DIR/scripts/audit_guard.py stage --root . --snapshot WORK/audit/snapshot.json --record WORK/audit/review.json --out WORK/audit/staged
```

Write the review record after actually reading the material. Do not auto-fill reader attestations from matching quotes. The helper stages validated edits into a new directory and leaves the original files untouched. For generated documents, authorized changes still need to go through the real editable source, build process and derived-copy checks.

## Tests and limits

```sh
python -B -m unittest discover -s tests -v
```

The tests cover source/evidence binding, exact replacements, overlapping edits, generated inputs, rollback, path checks, supported corrections and context-sensitive token checks. They include sound controls and known limits. See [VALIDATION.md](VALIDATION.md) for the release evidence and its scope.

Paragraph inventories support CR, LF and CRLF, including mixed endings and blank separator lines, without normalizing source bytes or edit offsets. If an older snapshot groups the source differently, regenerate it and genuinely re-attest the new units. The root name `staged_manifest.json` is reserved for staging metadata (case-insensitively); a nested file with that basename remains allowed. See the record contract for compatibility and parser limits.

[Synthetic prose cases](tests/fixtures/prose-review-cases.md) and their [separate author notes](tests/fixtures/prose-review-notes.md) support manual editorial regression checks. Withhold the notes until a reader's report is frozen; alternate evidence-supported wording is acceptable. These are now public maintenance fixtures, not a hidden benchmark. The unit suite does not automatically judge their semantics. [Scope development cases](tests/fixtures/scope-development-cases.md) exercise comparison, fitting and aggregate claims with sound controls. Future independent holdout evaluations need fresh examples, not this answer-bearing corpus.

Token checks read edits in complete document context. They catch a unit-only `ms` → `s` change in `12 ms` and removal of a contraction suffix. Capitalization and apostrophe typography alone do not change strength tokens. Reordered qualifiers still require explicit scope review; an honestly assessed meaning-preserving reorder does not need scientific evidence solely because its token order changed.

These checks remain incomplete heuristics. A false meaning or support assessment can pass. Native rendering, audience comprehension, factual support and scientific validity require real inspection and judgment. No test count or reviewer verdict establishes optimality, editorial superiority, publication readiness or acceptance.

## Revision history

[Validation notes](VALIDATION.md) record the evidence and limits for each revision. The [commit history](https://github.com/razaumair2203-ux/prose-and-objective-skill/commits/main/) preserves the exact changes.

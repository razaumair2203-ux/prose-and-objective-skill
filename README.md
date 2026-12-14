# Prose and Objective Skill

What will readers take away from your words? Is it what you meant?

Use `$prose-and-objective-skill` to review anything from one sentence to a long draft. It checks the reader's first impression, follows the purpose through the text and proposes specific changes where they help. Supply an approved version to check whether a revision lost something important. A review leaves the draft alone unless you authorize edits.

## Example

**Earlier wording**

If your train was cancelled, apply by Friday for a refund.

**New draft**

Your refund will arrive Friday.

**Review**

The reader now expects payment on Friday. The revision drops the cancellation condition and turns an application deadline into a payment promise. A customer could wait and miss the deadline.

**Suggested edit**

Keep the earlier wording unless the policy changed. The drafts alone cannot establish the current policy.

## Install in Codex

For a new personal installation use the [documented skills directory](https://developers.openai.com/codex/skills/).

```sh
git clone https://github.com/razaumair2203-ux/prose-and-objective-skill.git "$HOME/.agents/skills/prose-and-objective-skill"
```

If Codex already discovers a working copy, update it in place. Avoid duplicate installations.

## Try it

> Use $prose-and-objective-skill to review this for a first-time reader. What will they understand or do? Show where they might get lost. Keep my voice and propose only changes that matter.

Give the audience, purpose and constraints when known. Include relevant evidence for factual checks. In another assistant, share [SKILL.md](SKILL.md) as instructions and include the linked references needed for your task. File access and helper execution depend on the environment.

**Privacy**

Before sharing confidential or unpublished work, check permissions, applicable policies and the service's data settings. Remove sensitive details or use an approved environment. Protect local snapshots and review records too.

## Compare two drafts

A word search finds "Friday" in both versions above. The optional trace command shows the changed words around it, even when the count stays the same. It also surfaces a lost mention when the same name survives elsewhere. [Try the comparison](references/records.md#compare-revisions-without-a-review-record) on two local text files. The reviewer still has to decide what the change means.

## Optional file checks

The Python 3.12+ helper checks source versions, exact edit locations and evidence references. It can catch a stale proposal. It cannot judge whether a sentence is true or effective. The small comparisons in [VALIDATION.md](VALIDATION.md) establish no general advantage over plain prompting or measured time savings.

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

The tests cover source/evidence binding, exact replacements, overlapping edits, generated inputs, rollback, path checks, supported corrections and context-sensitive token checks. They include sound controls and known limits.

See the [record contract](references/records.md) for parser limits and [validation notes](VALIDATION.md) for test scope. Automated checks cannot establish meaning, audience comprehension or editorial superiority.

## License

[MIT](LICENSE)

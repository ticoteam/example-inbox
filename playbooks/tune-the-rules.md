# Tune the rules

Triggered by a repeating pattern in passes, or by the owner asking to file or protect something.
The outcome is one small change to `rules/mail-rules.yaml`, tested, with the owner's approval.

1. **State the pattern and the risk.** "Receipts from billing.vendor.example arrive weekly and are
   always archived" and "what if a real notice arrives from that domain?"
2. **Write the narrowest rule** that fits: exact sender or domain plus a subject word, not just a
   word. A filing rule goes below every protection; a new protection goes with the other protections
   at the top of `common`. For a judge rule, use the highest confidence you can justify for anything
   that archives.
3. **Dry-run against real mail:** `mail rules run --dry-run` and `mail rules explain <id>` for a
   few known messages, including one that must NOT match. Note the counts.
4. **Ask the owner** with `tico task comment <id> "@<person> <question>"`: the rule, what it would have done this month, and the
   worst case. A protection that only adds a label does not need approval.
5. **Land it** as a commit on this repository with a one-line message and the task id. Record the
   decision in `memory/decisions.md`.
6. **Watch the next pass.** If a rule misfiled something, remove it first, then discuss.

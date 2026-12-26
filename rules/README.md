# Rules

`mail-rules.yaml` is the only rules file for this mailbox. Order is behavior:

1. Protections (security, legal, money) with `never_archive: true`, first.
2. Filing rules (marketing, receipts, settled senders).
3. Judge rules, last. They add labels; they cannot undo a protection.

Every change comes with a reason on the task and a dry run. See `playbooks/tune-the-rules.md`.
Judge rules use the judge provider configured for the install; the judge's questions and thresholds
live in Tico's automation question sets (`tico automation question-sets`), not here.

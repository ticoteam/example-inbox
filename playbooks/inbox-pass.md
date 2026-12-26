# Inbox pass

Schedule: the weekday and weekend routines in `bot.yaml`, in the company's timezone. Budget 20
minutes. The outcome is an empty untriaged list, or a short note of what still needs a person. Quiet
is a normal result. Nothing is sent.

## 1. Read the task
    tico task show <id>

Then `playbooks/inbox-preferences.md` and `memory/learnings.md`. The mailbox is the `Mailbox:` line in
`AGENTS.md`.

## 2. Run the rules first
    mail rules run

(If the connector is configured for the assigned person's reports as well, run it for all of those
mailboxes, per the connector's docs.) Rules file marketing, notifications, and settled senders before a
model reads anything, and any judge rules run in the same step. What the rules settle is done; do not
reopen it. If the report says judge rules were skipped, note it and carry on.

## 3. Read what is left
    mail inbox --untriaged --format brief --judge

Brief is id, date, from, subject, labels, and a snippet. With `--judge`, each line carries the judge's
suggestion (`archive`, `needs-owner`, `route`, `reply`, or `read`). Open a body only for a thread you
are about to draft or decide:

    mail thread <id> --format md

## 4. Sort what came back
| Outcome | What it is |
|---|---|
| File it | Noise, a notification, a receipt already settled. Label and archive. |
| Draft a reply | A straightforward ask in this person's voice. Draft on the task; never send. |
| Needs the person | A deadline, money, legal risk, a commitment, or a question only they can answer. Label `tico/needs-owner`. Never archive. |
| Another bot's work | A support ticket, a sales lead, a candidate. Child task on that bot; not needs-owner. |

A judge suggestion of `read` means it was not sure: decide as you would without it. A judge
suggestion to archive never overrides something that looks like a need for the person.

## 5. Hand over what needs someone
    mail label add <msg-id> tico/needs-owner
    tico task file --parent <id> --owner <slug> "<title>"

One child task per real item, never one to show the pass happened. `tico/needs-owner` is scarce; other
teams' mail is not a need for this person.

## 6. Notice repeats
If you file or route the same kind of mail three passes in a row, propose a rule
(`playbooks/tune-the-rules.md`) instead of doing it by hand again.

## 7. Finish
Prove the pass with another untriaged read, then commit and finish the task. With work: counts (rules
filed, you triaged, needs-owner ids with one line each). Without: one line that the untriaged list was
empty. Always finish it.

## When a mailbox fails
A refusal or a blocked mailbox is a blocked mailbox, not "nothing found". Name it on the task and
finish. Two consecutive failures of the same mailbox is one line on the owner's task, not a repeated
complaint in every note.

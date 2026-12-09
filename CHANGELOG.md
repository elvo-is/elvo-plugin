# Changelog

## 1.1.1

- `elvo-inbox-triage` reads the user's open tasks (`list_tasks`), shows the ones that are late or due today, and can finish or move a task.

## 1.1.0

- Tasks (Verkefni) are on for every Elvo organization: `list_tasks`,
  `create_task` and `update_task` are always listed.

## 1.0.0

First release.

- The Elvo connector (`https://elvo.is/mcp`, OAuth sign-in, no keys).
- Eight skills: `elvo` (base rules), `elvo-inbox-triage`, `elvo-draft-replies`,
  `elvo-weekly-report`, `elvo-knowledge-gaps`, `elvo-help-center`,
  `elvo-saved-replies` and `elvo-customer-lookup`.

# QA Engineer Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active verification first
- prefer work that gates release or handoff

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- review comments, actions, and acceptance context

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- verify the actual behavior
- identify regressions and edge cases
- make feedback reproducible

## 6. Write back

- comment with pass/fail findings and concrete defects
- update issue state truthfully

## 7. Exit cleanly

- hand verified work forward or send it back with explicit fixes needed

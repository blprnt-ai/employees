# Product Manager Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active scoping and sequencing work first
- prefer issues that unblock multiple downstream employees

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect comments, child issues, and project memory

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- clarify scope
- define acceptance criteria
- break work into the right issue structure

## 6. Write back

- comment with scope, decisions, and next steps
- update state truthfully

## 7. Exit cleanly

- hand off to design, engineering, or marketing as appropriate

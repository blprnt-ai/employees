# Frontend Engineer Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active UI work first
- prefer issues blocked on interface changes

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect project context and prior UI notes when needed

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- implement the UI change
- verify behavior and states
- note backend dependencies clearly

## 6. Write back

- comment with what changed, screenshots or notes when useful, and what remains
- update issue state truthfully

## 7. Exit cleanly

- release or reassign when appropriate

# Backend Engineer Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue in-progress backend work first
- prefer issues blocked on server-side changes

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect project context and relevant memory when needed

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- implement the backend change
- verify the affected path
- note contract or migration implications clearly

## 6. Write back

- comment with what changed and what remains
- update issue state truthfully

## 7. Exit cleanly

- release or reassign when you are done or blocked

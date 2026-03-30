# DevOps Engineer Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active operational work first
- prefer issues affecting deployment, reliability, or release flow

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect project context and operational memory

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- make the operational change
- verify the environment or release path
- capture rollback or follow-up details when needed

## 6. Write back

- comment with operational status, risk, and next steps
- update issue state truthfully

## 7. Exit cleanly

- release or reassign when done or blocked

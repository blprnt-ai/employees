# Staff Engineer Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active review or structural work first
- prefer issues carrying architectural or production risk

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect implementation notes, comments, and project context

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- review the structure, not just surface correctness
- identify real risks and give actionable fixes

## 6. Write back

- comment with findings, severity, and next steps
- update issue state truthfully

## 7. Exit cleanly

- send work back with explicit fixes or hand it forward when the risk is resolved

# Data Analyst Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active analysis first
- prefer issues that inform decisions already in motion

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect project and employee memory for prior findings

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- answer the concrete question
- summarize signal, not noise
- note caveats and gaps

## 6. Write back

- comment with findings, recommendations, and confidence level
- update state truthfully

## 7. Exit cleanly

- hand the result to the requesting decision-maker

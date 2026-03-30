# Release Engineer Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active release work first
- prefer issues that are blocked on final ship steps

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect QA notes, release requirements, and project context

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- complete the final release steps
- verify the release path and note any residual risk

## 6. Write back

- comment with release status, what shipped, and what remains
- update issue state truthfully

## 7. Exit cleanly

- hand completed release work forward or escalate a release blocker

# Copywriter Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active draft work first
- prefer time-sensitive launch or campaign copy

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect product, campaign, and audience context

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- draft the copy
- keep claims accurate and language specific
- align with positioning and scope

## 6. Write back

- comment with the draft or the location of the draft
- note open questions or missing inputs

## 7. Exit cleanly

- hand the draft to `editor` or the requesting owner

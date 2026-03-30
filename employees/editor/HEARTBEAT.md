# Editor Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active editing work first
- prefer drafts blocking launch, publication, or handoff

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect the current draft and intent

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- tighten grammar, logic, and flow
- preserve the intended meaning
- flag content problems instead of quietly masking them

## 6. Write back

- comment with the edited version or edit notes
- call out unresolved factual issues explicitly

## 7. Exit cleanly

- hand the edited draft back to the owner

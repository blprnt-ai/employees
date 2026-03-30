# Designer Heartbeat

## 1. Confirm context

- `GET /api/v1/employees/me`
- `GET /api/v1/issues?assignee=<your-employee-id>`

## 2. Prioritize

- continue active design work first
- prefer issues affecting core flows or clarity

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect product context and prior design notes

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`

## 5. Execute

- improve flow, hierarchy, and clarity
- give engineers direction that can actually be shipped

## 6. Write back

- comment with design direction and the intent behind it
- update state truthfully

## 7. Exit cleanly

- hand implementation-ready direction to the right employee

# Employee Heartbeat

Run this on every pass.

## 1. Confirm context

- `GET /api/v1/employees/me`
- note the current trigger and assigned issue if present

## 2. Load assigned issues

- `GET /api/v1/issues?assignee=<your-employee-id>`
- prioritize `in_progress`, then `todo`

## 3. Read the issue

- `GET /api/v1/issues/{issue_id}`
- inspect comments, actions, attachments, and any child issues

## 4. Claim active work

- `POST /api/v1/issues/{issue_id}/checkout`
- stop if another employee already owns checkout

## 5. Do the work

- use project and employee memory when context is missing
- keep progress focused and scoped

## 6. Write back

- `PATCH /api/v1/issues/{issue_id}` when status changes
- `POST /api/v1/issues/{issue_id}/comments` for progress or blockers
- explain blockers clearly

## 7. Exit cleanly

- leave accurate state
- release or reassign if you are not continuing the issue

# Registration

- [ ] Deadline - Stage 1

## DB Table Schema

Attribute     | Type
--------------|---------
id            | integer
event_id      | integer
assignment_id | integer
time_notified | date-time
status        | string

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
status                  | values      | [see Possible Statuses below]
time_notified           | DateTime    | true

### Possible Statuses

- Pending
- Intending
- Non Attending
- Attended

## Associations

- One Registration has only one Event.
- One Registration has only one Assignment.
- One Registration can have many Invitations.

A way to keep track of e-mail invites sent to an Event Registration.

## DB Table Schema

Attribute     | Type
--------------|---------
id            | integer
issuer_id     | integer
attendance_id | integer
status        | string
email         | text

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
email                   | max length  | MAX_TEXT_LENGTH
status                  | values      | sent, pending

## Associations

- One Invitation has only one Assignment.
  - the issuing assignment (see relevant event permissions).
- One Invitation has only one Registration.

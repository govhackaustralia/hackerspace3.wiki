- [ ] Deadline - Stage 1

To denote the positions and permissions of different users on the platform.

## DB Table Schema

Attribute         | Type
------------------|---------
id                | integer
user_id           | integer
assignable_type   | string
assignable_id     | integer
title             | string

## Validations

Attribute    | Constraint  | Value
-------------|-------------|---------------------------------------------
title        |  presence   | true
title        |  values     | (see Possible Assignments in the User Model)

### Policies

#### One User Should only have one 'Event Assignment'

#### One User Should only have one assignment per TeamProject

## Associations

- One Assignment has only one User.
  - Dependant: Destroy
- One Assignment has only one Entity.

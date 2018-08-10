To store a record of a TeamProject entry into a Challenge at a particular
Checkpoint.

## DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
team_id          | integer
challenge_id     | integer
checkpoint_id    | integer
justification    | text
eligible         | boolean

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
justification           | max length  | MAX_TEXT_LENGTH

## Associations

- One Submission has only one TeamProject.
- One Submission has only one Challenge.
- One Submission has only one Checkpoint.

## Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Team Captain            | :o:     | :o:    |       |
Team Member             | :o:     | :o:    |       |
(Public User)           |         |        |  :o:  |

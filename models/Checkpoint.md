To store information on the deadlines for Competition Challenges.

## DB Table Schema

Attribute      | Type
---------------|---------
id             | integer
competition_id | integer
end_time       | date-time

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
end_time                | validity    | DateTime

## Associations

- One Checkpoint can have only one Competition.

## Permissions

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |  :o:   |   :o:  |       |  
Competition Director    |  :o:   |   :o:  |       |  
(Public User)           |        |        |  :o:  |  

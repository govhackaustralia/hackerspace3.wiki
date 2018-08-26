To store information on the deadlines for Competition Challenges.

## DB Table Schema

Attribute               | Type
------------------------|---------
id                      | integer
competition_id          | integer
name                    | string
end_time                | date-time
max_regional_challenges | integer
max_national_challenges | integer

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
end_time                | validity    | DateTime
max_regional_challenges | min         | 1
max_national_challenges | min         | 1

## Associations

- One Checkpoint can have only one Competition.

## Permissions

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |  :o:   |   :o:  |       |  
Competition Director    |  :o:   |   :o:  |       |  
(Public User)           |        |        |  :o:  |  

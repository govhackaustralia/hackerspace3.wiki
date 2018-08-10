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

## Permissions

### For National Event

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  

### For State Event

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  
Region Directors        |   :o:   |        |  :o:  |  
Region Support          |   :o:   |        |  :o:  |  

### For Competition Event

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  
Region Directors        |   :o:   |        |  :o:  |  
Region Support          |   :o:   |        |  :o:  |  
Event Hosts             |   :o:   |        |  :o:  |
Event Support           |   :o:   |        |  :o:  |

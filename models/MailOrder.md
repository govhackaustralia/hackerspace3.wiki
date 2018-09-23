A way to record Correspondence requests.

## DB Table Schema

Attribute     | Type
--------------|---------
id            | integer
bulk_mail_id  | integer
team_id       | integer
request_type  | string

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
request_type            | values      | none, leader, all

## Associations

- One MailOrder belongs to a BulkMail.
- One MailOrder belongs to a Team.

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

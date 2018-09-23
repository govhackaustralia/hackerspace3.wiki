A way to organise requests for bulk mails send outs.

## DB Table Schema

Attribute     | Type
--------------|---------
id            | integer
region_id     | integer
user_id       | integer
body          | text

## Associations

- One BulkMail belongs to a Region.
- One BulkMail belongs to a User.
  - This will be the sender.
- One BulkMail has many MailOrders.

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

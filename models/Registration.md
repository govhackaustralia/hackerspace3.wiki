To record a guest's attendance at an event.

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

## Permissions

### For National Event (Open and Open Invite)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |

### For National Event (Invite Only)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  

### For State Event (Open and Open Invite)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |  
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |

### For State Event (Invite Only)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |  

### For Competition Event (Open and Open Invite)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |
Event Host              |   :o:   |   :o:  |  :o:  |
Event Support           |   :o:   |   :o:  |  :o:  |
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |   

### For Competition Event (Invite Only)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |
Event Hosts             |   :o:   |   :o:  |  :o:  |
Event Support           |   :o:   |   :o:  |  :o:  |

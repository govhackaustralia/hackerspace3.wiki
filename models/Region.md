- [ ] Deadline - Stage 1

To record region information and act as placeholder to define relationships
between entities.

## DB Table Schema

Attribute       | Type
----------------|---------
id              | integer
name            | string
parent_id       | integer
time_zone       | string

## Validations

Attribute               | Constraint             | Value
------------------------|------------------------|----------
name                    | max length             | MAX_LOCATION_NAME_LENGTH
name                    | uniqueness             | true
time_zone               | values                 | [see Australian Time Zones below]

### Australian Time Zones

- (GMT+08:00) Perth
- (GMT+08:45) Australia/Eucla
- (GMT+09:30) Adelaide
- (GMT+09:30) Australia/Broken_Hill
- (GMT+09:30) Darwin
- (GMT+10:00) Australia/Currie
- (GMT+10:00) Australia/Lindeman
- (GMT+10:00) Brisbane
- (GMT+10:00) Canberra
- (GMT+10:00) Hobart
- (GMT+10:00) Melbourne
- (GMT+10:00) Sydney
- (GMT+10:30) Australia/Lord_Howe
- (GMT+11:00) Antarctica/Macquarie

## Associations

- One Region can have many Assignments as Assignable.
- One Region can have many child Regions.
- One Region can have many Events.
- One Region can have many DataSets.
- One Region can have many Challenges.
- One Region can have many Sponsorships as sponsorable.

### Possible Assignments

- Region Director
- Region Support

## Permissions

### For the Region Instance AND
### For Assignments to the Region Instance as Region Director AND
### For Assignments to the Region Instance as Region Support

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

### For the Challenge Instances Belonging to the Region Instance (approval only)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Competition Director    |         |   :o:  |       |  
(Public User)           |         |        |  :o:  |

### For the Challenge Instances Belonging to the Region Instance (remaining)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Competition Director    |   :o:   |   :o:  |       |  
Region Director         |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |

### For the ChallengeCriterion Instances Belonging to the Challenge Instance Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Competition Director    |   :o:   |   :o:  |       |  
Region Director         |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |

### For the Event Instances Marked as National Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

### For Event Instances Marked as State Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

### For Event Instances Marked as Competition Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
Event Hosts             |         |   :o:  |       |  
Event Support           |         |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

### For DataSet Instances Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |  
Region Directors        | :o:     | :o:    |       |  
Region Support          | :o:     | :o:    |       |
Sponsor Contacts        | :o:     | :o:    |       |
(Public User)           |         |        | :o:   |

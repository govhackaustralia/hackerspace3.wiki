- [ ] Deadline - Stage 1

To store information pertaining to a competition and act as record of
steak holder participation by serving as a point of assignment that can be read
on the whole platform.

## DB Table Schema

Attribute  | Type
-----------|-----
id         | integer
year       | integer

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
year                    | validity    | DateTime

## Associations

- One Competition can have many Assignments as assignable.
- One Competition can have many Checkpoints.
- One Competition can have many Criteria.
- One Competition can have many Datasets.
- One Competition can have many Sponsorships.

### Possible Assignments

- GovHack Management Team    
- Competition Director       
- Sponsorship Director       
- Chief Judge                
- VIP                        
- GovHack Volunteer          
- Participant                

## Permissions

### For the Competition Instance

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
(Admin)                 |  :o:   |        |       |  
GovHack Management Team |        |   :o:  |       |  
Competition Director    |        |   :o:  |       |  
(Public User)           |        |        |  :o:  |  

### For Assignments to the Instance as GovHack Management Team

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
(Admin)                 |   :o:  |   :o:  |  :o:  |  
GovHack Management Team |   :o:  |   :o:  |  :o:  |   

### For Assignments to the Competition Instance as Competition Director AND
### For Assignments to the Competition Instance as Sponsorship Director AND
### For Assignments to the Competition Instance as Chief Judge AND
### For Assignments to the Competition Instance as VIP AND
### For Assignments to the Competition Instance as GovHack Volunteer

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |   :o:  |   :o:  |  :o:  |  

### For Assignments to the Competition Instance as Participant

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |   :o:  |   :o:  |  :o:  |  
(Authenticated User)    |   :o:  |        |       |  

### For the Checkpoint Instances Belonging to the Competition Instance

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |  :o:   |   :o:  |       |  
Competition Director    |  :o:   |   :o:  |       |  
(Public User)           |        |        |  :o:  |  

### For Criterion Instances Belonging to the Competition Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |   
Competition Director    | :o:     | :o:    |       |
Chief Judge             | :o:     | :o:    |       |

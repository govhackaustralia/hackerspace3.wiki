To act as a central location for all things to do with a team's works.

## DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
event_id         | integer

### Policies

#### Team's Event must be a Competition Event

#### No Duplicate Team names in the same ...Competition? Event?

## Associations

- One Team has one Event
- One Team has many Projects
- One Team has one current Project
- One Team has many TeamDatasets
- One Team has many Submissions.

### Possible Assignments

- Team Captain
- Team Member

## Permissions

### For the Team Instance AND
### For the Team Instance's Project Instances AND
### For the Team Instance's Submission Instances AND
### For the Team Instance's TeamDataset Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Team Captain            | :o:     | :o:    |       |
Team Member             | :o:     | :o:    |       |
(Public User)           |         |        |  :o:  |

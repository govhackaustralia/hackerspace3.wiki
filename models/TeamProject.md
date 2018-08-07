# TeamProject

To act as a central location for all things to do with a team's works.

## DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
event_id         | integer
status           | string

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
status                  | values      | [active, non-active]

### Policies

#### TeamProject's Event must be a Competition Event

## Associations

- One TeamProject has one Event
- One TeamProject has many TeamProjectVersions
- One TeamProject has many TeamProjectDatasets
- One TeamProject has many Submissions.

### Possible Assignments

- Team Captain
- Team Member

## Permissions

### For the TeamProject Instance AND
### For the TeamProject Instance's TeamProjectVersion Instances AND
### For the TeamProject Instance's Submission Instances AND
### For the TeamProject Instance's TeamProjectDataset Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Team Captain            | :o:     | :o:    |       |
Team Member             | :o:     | :o:    |       |
(Public User)           |         |        |  :o:  |

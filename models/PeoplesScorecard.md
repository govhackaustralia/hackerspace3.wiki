To Organise Judgements from a People Choice.

## DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
assignment_id    | integer
entry_id         | string

## Associations

- One PeoplesScorecard belongs to an Assignment.
  - Assignment of Participant to the competition.
- One PeoplesScorecard belong to an Entry.
- One PeoplesScorecard can have many PeoplesJudgements

## Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Participant             | :o:     | :o:    |       |  

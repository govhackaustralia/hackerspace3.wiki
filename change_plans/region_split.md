# Region Split

## Current Models

### Region

Attribute       | Type
----------------|---------
id              | integer
name            | string
parent_id       | integer
time_zone       | string
award_release   | date-time

## Proposed Models

### ShellRegion

Attribute       | Type
----------------|---------
id              | integer
name            | string
time_zone       | string

### Region

Attribute       | Type
----------------|---------
id              | integer
competition_id   | integer
award_release   | date-time
super_region    | boolean

AND Remove competition_id from Challenge, DataSet, Event 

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
award_release   | date-time
super_region    | boolean

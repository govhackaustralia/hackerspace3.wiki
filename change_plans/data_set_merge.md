# Data Set Merge

## Current Models

### DataSet

Attribute        | Type
-----------------|---------
id               | integer
region_id        | integer
competition_id   | integer
name             | string
url              | string
description      | text

### TeamDataSet

Attribute          | Type
-------------------|---------
id                 | integer
team_id            | integer
name               | string
description        | text
description_of_use | text
url                | string

### ChallengeDataSet

Attribute          | Type
-------------------|---------
id                 | integer
challenge_id       | integer
data_set_id        | integer

## Proposed Models

### DataSet

Attribute        | Type
-----------------|---------
id               | integer
name             | string
url              | string
description      | text

### Dataship

Attribute        | Type
-----------------|---------
id               | integer
shipable_id      | integer
shipable_type    | string
data_set_id      | integer

### DataDescription

Attribute        | Type
-----------------|---------
id               | integer
dataship_id      | integer
entry            | text

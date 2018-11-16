# Sponsorship Merge

## Current Models

### Sponsorship

Attribute           | Type
--------------------|---------
id                  | integer
sponsor_id          | integer
sponsorship_type_id | integer
sponsorable_type    | string
sponsorable_id      | integer
approved            | boolean (default: false)

### ChallengeSponsorship

Attribute      | Type
---------------|---------
id             | integer
sponsor_id     | integer
challenge_id   | integer
approved       | boolean

### EventPartnership

Attribute      | Type
---------------|---------
id             | integer
event_id       | integer
sponsor_id     | integer
approved       | boolean

## Proposed Models

### Sponsorship

Attribute           | Type
--------------------|---------
id                  | integer
sponsor_id          | integer
sponsorable_type    | string
sponsorable_id      | integer
approved            | boolean (default: false)

### SponsorshipPlacement

Attribute           | Type
--------------------|---------
id                  | integer
sponsorship_id      | integer
sponsorship_type_id | integer

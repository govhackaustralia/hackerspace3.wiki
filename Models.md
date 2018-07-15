# Model Design and Policies

The below to be completed as part of Stage 1.

## User

To be implemented by the Devise Gem + other specified attributes required to
meet specification.

Attribute  | Type
-----------|-----
id         | integer
email      | string

+ Devise Attributes
+ Onmiauth Attributes
+ Timestamps

## ProfilePic

To store User profile picture source locations.

Attribute  | Type
-----------|-----
id         | integer
source     | string
url        | string

+ timestamps

### Policies

#### PictureOrder

If none is specified, a User's ProfilePic should be chosen in the below order of
priority.

1. Google
1. GovHack
1. Gravatar


## Manager

To denote managers and contacts for Sponsor, Region, and Event.

Attribute     | Type
--------------|---------
id            | integer
user_id       | integer
location_type | string
location_id   | integer

## Sponsor

To hold information on organisations sponsoring the competition
entities.

## Sponsorship

To assign Sponsors to predetermined competition entities.

Attribute        | Type
-----------------|---------
id               | integer
user_id          | integer
sponsorable_type | string
sponsorable_id   | integer

### Policies

#### SponsorshipScope

Currently sponsorship scope will be restricted to the below competition
entities.

- Event
- Region
- Competition

##### Future

Can be extended to TeamProject

## Competition

## Region

## Event

## Intention

Attribute       | Type
----------------|---------
id              | integer
gatherable_type | string
gatherable_id   | integer
response        | string
privilege       | boolean

## Invitation

Attribute     | Type
--------------|---------
id            | integer
issuer_id     | integer
spot_id       | integer
email         | text

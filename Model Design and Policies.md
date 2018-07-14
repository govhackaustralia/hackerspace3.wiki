# Model Design and Policies

The below to be completed as part of Stage 1.

## User

To be implemented by the Devise Gem + other specified attributes required to
meet specification.

Attribute  | Type
-----------|-----
id         | integer
email      | string

???

[devise attributes]

## ProfilePic

To store User profile picture source locations.

Attribute  | Type
-----------|-----
id         | integer
source     | string
url        | string

### Policies

#### PictureOrder

If none is specified, a User's ProfilePic should be chosen in the below order of
priority.

1. Google
1. HackSpace
1. Gravatar

## Omniauth/Google

[To be investigated further.]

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

Attribute     | Type
--------------|---------
id            | integer
user_id       | integer
entity_type   | string
entity_id     | integer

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

## Attendance

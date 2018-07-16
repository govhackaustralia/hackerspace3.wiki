# Model Design and Policies

## User

- [ ] Deadline - Stage 1

To be implemented by the Devise Gem + other specified attributes required to
meet specification.

Attribute                         | Type
----------------------------------|--------------------------
id                                | integer
email                             | string (required)
full_name                         | string (required)
preferred_name                    | string
profile_pic_source                | string
dietary_requirements              | text
mailing_list                      | boolean (default: false)
challenge_sponsor_contact_place   | boolean (default: false)
challenge_sponsor_contact_enter   | boolean (default: false)
my_project_sponsor_contact        | boolean (default: false)
me_govhack_contact                | boolean (default: false)
t-shirt_size                      | string
[banking_details]                 | [multiple]
[flight_preferences]              | [multiple]
[room_share_preferences]          | [multiple]
mgmt_team                         | boolean (default: false)
volunteer                         | boolean (default: false)
sponsor_contact                   | boolean (default: false)
judge                             | boolean (default: false)
sponsor_director                  | boolean (default: false)
competition_director              | boolean (default: false)
chief_judge                       | boolean (default: false)
region_director                   | boolean (default: false)
region_support                    | boolean (default: false)
event_host                        | boolean (default: false)
event_support                     | boolean (default: false)

+ Devise Attributes
+ Onmiauth Attributes
+ Timestamps

 :bulb: Plan is to move all permissions into a Permission model to be merged
 with the Manager model.

### Policies

#### GovHackAuthentication

- [ ] Deadline - Stage 1

This will be implemented with Devise.

#### GoogleAccountAuthentication

- [ ] Deadline - Stage 1

This will be implemented with Omniauth.

##### Future

Using Omniauth this can easily be extended to include other providers.

## Manager

- [ ] Deadline - Stage 1

To denote managers and contacts for Sponsor, Region, and Event.

Attribute     | Type
--------------|---------
id            | integer
user_id       | integer
location_type | string
location_id   | integer

## ProfilePic

- [ ] Deadline - Stage 1

To store User profile picture source locations.

Attribute  | Type
-----------|-----
id         | integer
source     | string
url        | string

+ timestamps

### Policies

#### PictureOrder

- [ ] Deadline - Stage 1

If none is specified, a User's ProfilePic should be chosen in the below order of
priority.

1. Google
1. GovHack
1. Gravatar

## SocialMediaHandles

- [ ] Deadline - Stage 1

To record the social media handles of registerd users.

Attribute  | Type
-----------|-----
id         | integer
user_id    | integer
platform   | string
handle     | string

## Feedback

- [ ] Deadline - Stage 1

To record such information from users as, 'how did you hear about us?', 'what
did you think of the competition?'.

Attribute  | Type
-----------|-----
id         | integer
user_id    | integer
question   | string
answer     | text

## Region

- [ ] Deadline - Stage 1

Attribute       | Type
----------------|---------
id              | integer

## Event

- [ ] Deadline - Stage 1

To manage information concerning all competition events.

Attribute         | Type
------------------|---------
id                | integer
region_id         | integer (not null)
name              | string  (not null)
email             | string
twitter           | string
address           | text
accessibility     | text
youth_support     | text
capacity          | integer
parking           | text
public_transport  | text
operation_hours   | text
catering          | text
lat               | float
long              | float

:exclamation: twitter can be moved into SocialMediaHandles this will allow
events to incorporate other platforms.

### State Events Additional

Attribute         | Type
------------------|---------
date              | date
registration_type | string


### Policies

#### EventStaff

An event must be able to be assigned the below.

- Event Host
- Event Support

## Sponsor

To hold information on organisations sponsoring competition
entities.

Attribute        | Type
-----------------|---------
id               | integer
name             | string
logo             | string
approved         | boolean
description      | text
url              | url

:exclamation: logo can be moved into ProfilePic.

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
intention_id  | integer
email         | text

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

+ Devise Attributes
+ Onmiauth Attributes
+ Timestamps

### Policies

#### GovHackAuthentication

- [ ] Deadline - Stage 1

This will be implemented with Devise.

#### GoogleAccountAuthentication

- [ ] Deadline - Stage 1

This will be implemented with Omniauth.

##### Future

Using Omniauth this can easily be extended to include other providers.

## Assignment

- [ ] Deadline - Stage 1

To denote the positions and permissions of different users on the platform.

Attribute         | Type
------------------|---------
id                | integer
entityable_type   | string
entityable_id     | integer
assignable_type   | string
assignable_id     | integer
title             | string
status            | string

### Description of Attributes and Values

#### Entityable Type

The model instance that has the assignment to another entity.

Possible values include,

  - User
  - Sponsor
  - TeamProject

#### Assignable Type

The model instance that is being assigned to.

Possible values include,

  - Competition
  - Sponsor
  - Region
  - Event
  - Challenge
  - TeamProject
  - Submission

#### Title

The title of given to the assignment which can be used to direct policies and
set privileges.

Possible values include,

  - GovHack Management Team
  - Region Directors
  - Region Support
  - Event Hosts
  - Event Support
  - Sponsorship Director
  - Sponsor Contact
  - GovHack Volunteers
  - Judges
  - Competition Director
  - Chief Judge
  - Participant
  - VIP
  - Team Member
  - Team Captain

#### Status

A label that denotes the state of the assignment.

Possible values include,

   - active
   - inactive
   - captain
   - attending
   - pending
   - not-attending

A full list of these combinations appear below.

- Competition
  - GovHack Management Team
  - Competition Sponsor
  - Competition Director
- Sponsor
  - Sponsorship Director
  - Sponsor Contact
- Region
  - Region Directors
  - Region Support
  - Region Sponsor
  - Sponsor
- Event
  - Event Hosts
  - Event Support
  - Event Sponsor
  - Participant
  - VIP
- Challenge
  - Challenge Sponsor
  - Judge
- TeamProject
  - Team Captain
  - Team Member
- Submission
  - Team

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

## Competition

- [ ] Deadline - Stage 1

Attribute  | Type
-----------|-----
id         | integer
start_time | datetime
end_time   | datetime

## Checkpoint

Attribute  | Type
-----------|-----
id         | integer
end_time   | datetime

## Region

- [ ] Deadline - Stage 1

Attribute       | Type
----------------|---------
id              | integer
name            | string
parent_id       | integer
offset          | float

### Associations

#### Possible Assignments To

Entity       | Title             
-------------|-------------------
User         | Region Director
User         | Region Support
Sponsor      | Region Sponsor

#### Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :x:   |   :x:  |       |  
Public User             |         |        |  :x:  |  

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
date              | date
registration_type | string

### Future

Twitter can be moved into SocialMediaHandles this will allow events to
incorporate other platforms.

## Sponsor

- [ ] Deadline - Stage 1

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

## Invitation

Attribute     | Type
--------------|---------
id            | integer
issuer_id     | integer
intention_id  | integer
email         | text

## FlightOption

## PromoCode

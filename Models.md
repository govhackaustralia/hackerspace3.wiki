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
[devise_attributes]               | [multiple]
[omniauth_attributes]             | [multiple]
[banking_details]                 | [multiple]
[flight_preferences]              | [multiple]
[room_share_preferences]          | [multiple]

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
full_name               |  max length | :question:
preferred_name          |  max length | :question:
email                   |  validity   | VALID_EMAIL_REGEX
profile_pic_source      |  values     | GovHack, Google, Gravitar
dietary_requirements    |  max length | :question:
t-shirt_size            |  values     | S, M, L, etc

### Associations

- One User can have many Assignments as Entityable
- One User can have many ProfilePics
- One User can have many SocialMediaHandles
- One User can have many Feedbacks

#### Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Authenticated User      |   :o:   |   :o:  |   :o: |  :o:
GovHack Management Team |   :o:   |   :o:  |   :o: |  :o:

### Policies

#### GovHackAuthentication

- [ ] Deadline - Stage 1

This will be implemented with Devise.

#### GoogleAccountAuthentication

- [ ] Deadline - Stage 1

This will be implemented with Omniauth.

##### Future

Using Omniauth this can easily be extended to include other providers.

#### PictureOrder

- [ ] Deadline - Stage 1

If none is specified, a User's ProfilePic should be chosen in the below order of
priority.

1. Google
1. GovHack
1. Gravatar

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

### Validations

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
  - Attendee
  - Team Member

#### Status

A label that denotes the state of the assignment.

Possible values include,

   - active
   - inactive
   - captain
   - attending
   - pending
   - not-attending

## ProfilePic

- [ ] Deadline - Stage 1

To store User profile picture source locations.

Attribute  | Type
-----------|-----
id         | integer
user_id    | integer
source     | string
url        | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
source                  |  values     | GovHack, Google, Gravitar
user_id, source         |  unique     | true

### Associations

One ProfilePic will have only one User.

## SocialMediaHandles

- [ ] Deadline - Stage 1

To record the social media handles of registered users.

Attribute  | Type
-----------|-----
id         | integer
user_id    | integer
platform   | string
handle     | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
source                  |  values     | Facebook, Twitter, GitHub
user_id, platform       |  unique     | true
preferred_name          |  max length | :question:

### Associations

One SocialMediaHandle will have only one User.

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

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
question                |  max length | :question:
answer                  |  max length | :question:

### Associations

One Feedback will have only one User.

## Competition

- [ ] Deadline - Stage 1

Attribute  | Type
-----------|-----
id         | integer
start_time | datetime
end_time   | datetime

### Validations

#### Only One Competition at a Time

Because Regions persist beyond a Competition; and because Challenges and Events
belong to a Region; the only way to find out if an Event or a Challenge falls
within a Competition is to compare the dates. For this reason, no two
Competitions should cross over in time.

### Associations

- One Competition can have many Checkpoints

#### Possible Assignments To

Entity       | Title             
-------------|-------------------
User         | GovHack Management Team
User         | Competition Director
User         | GovHack Volunteers
User         | Sponsorship Director

### Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |         |   :o:  |       |  
Competition Director    |         |   :o:  |       |  
Public User             |         |        |  :o:  |  

## Checkpoint

Attribute      | Type
---------------|-----
id             | integer
competition_id | integer
end_time       | datetime

## Region

- [ ] Deadline - Stage 1

Attribute       | Type
----------------|---------
id              | integer
name            | string
parent_id       | integer
offset          | float

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | :question:
offset                  | values      | :question:

#### Possible Assignments To

Entity       | Title             
-------------|-------------------
User         | Region Director
User         | Region Support
Sponsor      | Region Sponsor

### Associations

- One Region can have many child Regions.
- One Region can have many Events.
- One Region can have many Assignments as Assignable.

### Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Public User             |         |        |  :o:  |  

## Event

- [ ] Deadline - Stage 1

To manage information concerning all competition events.

Attribute         | Type
------------------|---------
id                | integer
region_id         | integer (not null)
name              | string  (not null)
type              | string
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

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | :question:
type                    | values      | Local, State, National
email                   | validity    | VALID_EMAIL_REGEX
twitter                 | max length  | :question:

#### Possible Assignments To

Entity       | Title             | Possible Statuses
-------------|-------------------|----------------
User         | Region Director   | Active, Inactive
User         | Region Support    | Active, Inactive
User         | Event Hosts       | Active, Inactive
User         | Event Support     | Active, Inactive
User         | VIP               | Waiting, Intending, Non-Attending
User         | Attendee          | Waiting, Intending, Non-Attending

### Associations

- One Event can have many Assignments as Assignable.

### Permissions

#### For Events of Type National

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Public User             |         |        |  :o:  |  

#### For Events of Type State

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
Public User             |         |        |  :o:  |  

#### For Events of Type Local

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
Event Hosts             |         |   :o:  |       |  
Event Support           |         |   :o:  |       |  
Public User             |         |        |  :o:  |  

### Policies

#### Waitlist

Attendees will be counted based on when they changed their status to
'Intending'.

The number of Intendings will be counted and those who fall outside of the
capacity count of the venue will be put on the waitlist.

:exclamation: For this reason, it is very important that a User not have their
title changed from VIP to Attendee as this would potentially push a previously
accepted attendee into the waitlist.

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

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | :question:

#### Possible Assignments To

Entity       | Title             | Possible Statuses
-------------|-------------------|----------------
User         | Sponsor Contact   | Active, Inactive

### Associations

- One Sponsor can have many Assignments as both Entityable and Assignable.

### Permissions

#### Approved Attribute

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |         | :o:    |       |  

#### Remaining Attributes in Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |  
Region Directors        | :o:     | :o:    |       |  
Sponsorship Director    | :o:     | :o:    |       |  
Sponsor Contact         |         | :o:    |       |  

## Invitation

Attribute     | Type
--------------|---------
id            | integer
issuer_id     | integer
intention_id  | integer
email         | text

## FlightOption

## PromoCode

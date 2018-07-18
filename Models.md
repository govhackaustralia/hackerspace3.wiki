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

#### One Assignment Instance per Assignable Instance

A User may not have multiple assignments to the same assignable instance.

### Associations

- One User can have many ProfilePics
- One User can have many SocialMediaHandles
- One User can have many Feedbacks
- One User can have many Assignments as Entityable
  - To Competition
    - as GovHack Management Team
    - as a Competition Director
    - as a Sponsorship Director
    - as a Chief Judge
    - as a GovHack Volunteer
    - as a VIP
    - as a Participant
  - To Region
    - as a Region Director
    - as a Region Support
  - To Event
    - as an Event Host
    - as an Event Support
  - To TeamProject
    - as a Team Member
  - To Sponsor
    - as a Sponsor Contact
  - To Challenge
    - as a Judge

#### Permissions

#### Specific Attributes - Information Request Booleans

Title                   | Scope | Create  | Update | Read  | Destroy  
------------------------|-------|---------|--------|-------|---------
GovHack Management Team |  all  |   n/a   |   :o:  |   :o: |   n/a

#### Rest of Instance

Title                   | Create  | Update | Read  | Destroy  
------------------------|---------|--------|-------|---------
(Authenticated User)    |   :o:   |   :o:  |   :o: |  :o:
GovHack Management Team |   :o:   |   :o:  |   :o: |  :o:

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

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
  - DataSet

#### Assignable Type

The model instance that is being assigned to.

Possible values include,

  - Competition
  - Sponsor
  - Region
  - Event
  - Challenge
  - TeamProject

#### Title

The title of given to the assignment which can be used to direct policies and
set privileges.

Possible values include,

  - GovHack Management Team
  - Competition Director
  - Region Directors
  - Region Support
  - Event Hosts
  - Event Support
  - GovHack Volunteers
  - Sponsorship Director
  - Sponsor Contact
  - Chief Judge
  - Judge
  - VIP
  - Team Member
  - Participant

#### Status

A label that denotes the state of the assignment.

Possible values include,

   - active
   - inactive
   - captain
   - pending
   - intending
   - not-attending
   - attended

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
  - Dependant Destroy

#### Permissions

System Managed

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
  - Dependant Destroy

#### Permissions

System Managed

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

:exclamation: @Cruion Does the current setup meet GovHack's needs?
Consider breaking up into FeedbackText and FeedbackString responding to a
particular Question?

### Associations

One Feedback will have only one User.

:question: What is the policy around retaining or not retaining a User's
feedback once a user has been destroy?

#### Permissions

System Managed

## Competition

- [ ] Deadline - Stage 1

To store information pertaining to a competition and act as record of
steak holder participation by serving as a point of assignment that can be read
on the whole platform.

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

- One Competition can have many assignments as Assignable.
- One Competition can have many Checkpoints

#### Possible Assignments To

Entity       | Title             
-------------|-------------------
User         | GovHack Management Team
User         | Competition Director
User         | Sponsorship Director
User         | Chief Judge
User         | VIP
User         | GovHack Volunteer
User         | Participant

### Permissions

#### For the Competition Instance

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
(Admin)                 |  :o:   |        |       |  
GovHack Management Team |        |   :o:  |       |  
Competition Director    |        |   :o:  |       |  
(Public User)           |        |        |  :o:  |  

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

#### For the Checkpoint Instances Belonging to the Competition Instance

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |  :o:   |   :o:  |       |  
Competition Director    |  :o:   |   :o:  |       |  
(Public User)           |        |        |  :o:  |  

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

#### For Assignments to the Instance as GovHack Management Team

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
(Admin)                 |   :o:  |   :o:  |  :o:  |  
GovHack Management Team |   :o:  |   :o:  |  :o:  |   

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

#### For Assignments to the Competition Instance as Competition Director AND
#### For Assignments to the Competition Instance as Sponsorship Director AND
#### For Assignments to the Competition Instance as Chief Judge AND
#### For Assignments to the Competition Instance as VIP AND
#### For Assignments to the Competition Instance as GovHack Volunteer AND
#### For Assignments to the Competition Instance as Participant

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |   :o:  |   :o:  |  :o:  |  

:grey_exclamation: If someone is signing up for the first time and does not have
a shell account they will be assigned to the current Competition as a
Participant.

## Checkpoint

To store information on the deadlines for Competiton Challenges.

Attribute      | Type
---------------|---------
id             | integer
competition_id | integer
end_time       | datetime

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | validity    | DateTime

### Associations

- One Checkpoint can have only one Competition

## Region

- [ ] Deadline - Stage 1

To record the region

Attribute       | Type
----------------|---------
id              | integer
name            | string
parent_id       | integer
offset          | float

### Validations

Attribute               | Constraint  | Value
------------------------|------------------------|----------
name                    | max length or values?  | :question: eg QLD, NSW? Both?
name                    | uniqueness             | true
offset                  | values                 | :question:

#### Possible Assignments To

Entity       | Title             
-------------|-------------------
User         | Region Director
User         | Region Support
Sponsor      | Region Sponsor

### Associations

- One Region can have many Assignments as Assignable.
- One Region can have many child Regions.
- One Region can have many Events.
- One Region can have many DataSets
- One Region can have many Challenges

### Permissions

#### For the Region Instance AND
#### For Assignments to the Region Instance as Region Director AND
#### For Assignments to the Region Instance as Region Support AND
#### For Assignments to the Region Instance as Region Sponsor AND

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

### For the Challenge Instances Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Competition Director    |   :o:   |   :o:  |       |  
Region Director         |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

### For the Event Instances Marked at Local Belonging to the Region Instance



## Event

- [ ] Deadline - Stage 1

To manage information concerning all competition events.

Attribute         | Type
------------------|---------
id                | integer
region_id         | integer (not null)
name              | string  (not null)
type              | string
registration_type | string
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

### Future

Twitter can be moved into SocialMediaHandles this will allow events to
incorporate other platforms.

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | :question:
type                    | values      | Local, State, National
registration_type       | values      | Open, Open Invitation, Invitations Only
email                   | validity    | VALID_EMAIL_REGEX
twitter                 | max length  | :question:

:question: @Cruion What is a more accurate name for what is designated in the
spec as 'Event Location'? 'Local Event'? 'Competition Event'?

#### Possible Assignments To

Entity       | Title             | Possible Statuses
-------------|-------------------|----------------
User         | Region Director   | Active, Inactive
User         | Region Support    | Active, Inactive
User         | Event Hosts       | Active, Inactive
User         | Event Support     | Active, Inactive
User         | VIP               | Waiting, Intending, Non-Attending
User         | Participant       | Waiting, Intending, Non-Attending

### Associations

- One Event can have many Assignments as Assignable.

### Permissions

#### For Events of Type National

##### For the Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Public User             |         |        |  :o:  |  

##### For the Instance's Assignments

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |

:exclamation: Remember, can only update status, not title.

:exclamation: Remember, VIP and Participant can only create when invite set to
open or open invite.

##### For the Instance's Invitations

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  

#### For Events of Type State

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
Public User             |         |        |  :o:  |  

##### For the Instance's Assignments

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |  
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |

:exclamation: Remember, can only update status, not title.

:exclamation: Remember, VIP and Participant can only create when invite set to
open or open invite.

##### For the Instance's Invitations

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  
Region Directors        |   :o:   |        |  :o:  |  
Region Support          |   :o:   |        |  :o:  |  

#### For Events of Type Local

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
Event Hosts             |         |   :o:  |       |  
Event Support           |         |   :o:  |       |  
Public User             |         |        |  :o:  |  

##### For the Instance's Assignments

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |
Event Hosts             |   :o:   |   :o:  |  :o:  |
Event Support           |   :o:   |   :o:  |  :o:  |
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |   

:exclamation: Remember, can only update status, not title.

:exclamation: Remember, VIP and Participant can only create when invite set to
open or open invite.

##### For the Instance's Invitations

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  
Region Directors        |   :o:   |        |  :o:  |  
Region Support          |   :o:   |        |  :o:  |  
Event Hosts             |   :o:   |        |  :o:  |
Event Support           |   :o:   |        |  :o:  |

### Policies

#### Waitlist

Attendees will be counted based on when they changed their status to
'Intending'.

The number of Intendings will be counted and those who fall outside of the
capacity count of the venue will be put on the waitlist.

:exclamation: For this reason, it is very important that a User's Assignment's
title not be changed from anything to Participant as this would potentially push
 a previously accepted and notified participant into the waitlist.

## Sponsor

- [ ] Deadline - Stage 1

To hold information on organisations sponsoring competition
entities.

Attribute        | Type
-----------------|---------
id               | integer
name             | string
logo             | string
approved         | boolean (default: false)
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
assignment_id | integer
status        | string
email         | text

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
email                   | max length  | :question:
status                  | values      | sent, pending

:exclamation: Can discuss the Policies around sending e-mails.

### Associations

- One Invitation has only one Assignment.

## FlightOption

## PromoCode

## TeamProject

To store all information concerning a team and corresponding project.

Attribute        | Type
-----------------|---------
id               | integer
title            | string (none null)
thumbnail        | string
high_res_img     | string
description      | text
data_story       | text
event_id         | integer
source_code_url  | string
video_url        | string
homepage_url     | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
title                   | max length  | :question:
description             | max length  | :question:
data_story              | max length  | :question:
source_code_url         | max length  | :question:
video_url               | max length  | :question:
homepage_url            | max length  | :question:

#### Possible Assignments To

Entity       | Title             | Possible Statuses
-------------|-------------------|----------------
User         | Member            | Captain, Nominated, Active, Non-active
DataSet      | Project DataSet   | Primary, Secondary

### Associations

- One TeamProject has many Assignments.

### Permissions

#### For the Instance and its Corresponding Submission Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |         |        |       |  :o:
Member                  | :o:     | :o:    |       |  :o:
Public User             |         |        |  :o:  |

## Submission

To store a record of a TeamProject entry into a Challenge at a particular
Checkpoint.

Attribute        | Type
-----------------|---------
id               | integer
team_project_id  | integer
challenge_id     | integer
checkpoint_id    | integer
justification    | text
eligible         | boolean (default: false)

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
justification           | max length  | :question:

### Associations

- One Submission has only one TeamProject
- One Submission has only one Challenge
- One Submission has only one Checkpoint

## Challenge

Attribute        | Type
-----------------|---------
id               | integer
region_id        | integer
name             | string
short_desc       | text
long_desc        | text
eligibility      | text
img_url          | string
video_url        | string
data_set_url     | string
approved         | boolean (default: false)

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | :question:
short_desc              | max length  | :question:
long_desc               | max length  | :question:
eligibility             | max length  | :question:
img_url                 | max length  | :question:
video_url               | max length  | :question:
data_set_url            | max length  | :question:

#### Possible Assignments To

Entity       | Title             | Possible Statuses
-------------|-------------------|----------------
User         | Judge             | active, non-active

### Associations

- One Challenge has only one Region.
- One Challenge can have many Assignments as assignable.

## DataSet

Attribute        | Type
-----------------|---------
id               | integer
region_id        | integer
name             | string
url              | string
description      | text

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | :question:
url                     | max length  | :question:
description             | max length  | :question:

### Associations

One DataSet has only one Region
One DataSet can have many Assignments an Entityable.

### Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |  
Region Directors        | :o:     | :o:    |       |  
Region Support          | :o:     | :o:    |       |
Sponsor Contacts        | :o:     | :o:    |       |
Public User             |         |        | :o:   |

## Criteria

Attribute        | Type
-----------------|---------
id               | integer
[criteria]       | [multiple]
category         | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
category                | values      | people's choice, competition

### Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |   
Competition Director    | :o:     | :o:    |       |
Chief Judge             | :o:     | :o:    |       |

## Judgement

Attribute        | Type
-----------------|---------
id               | integer
submission_id    | integer
assignment_id    | integer
criteria_id      | integer
score            | integer

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
score                   | range       | 1-10

### Associations

- One Judgement has only one Submission Instance.
- One Judgement has only one Assignment Instance.
  - This will be the Judges Assignment to the ßChallenge.
- One Judgement has only one Criteria Instance.

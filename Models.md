# Models

Model designs, including...

- DB Table Schema
- Validations
- Associations
- Possible Assignments
- Permissions

**Note on Permissions**: Parenthesis around a title means the title sits outside
the Assignment permissions framework.

**Note on Validations**: Constant values listed in the values column can be
found in [Constants](Constants).

## Index

- [User](Models#user)
- [Assignment](Models#assignment)
- [Competition](Models#competition)
- [Checkpoint](Models#checkpoint)
- [Region](Models#region)
- [Event](Models#event)
- [PromoCode](Models#promocode)
- [Registration](Models#registration)
- [Invitation](Models#invitation)
- [Sponsor](Models#sponsor)
- [Sponsorship](Models#sponsorship)
- [SponsorshipType](Models#sponsorshiptype)
- [TeamProject](Models#teamproject)
- [TeamProjectVersion](Models#teamprojectversion)
- [TeamProjectDataset](Models#teamprojectdataset)
- [Submission](Models#submission)
- [Challenge](Models#challenge)
- [ChallengeCriterion](Models#challengecriterion)
- [Dataset](Models#dataset)
- [Criterion](Models#criterion)
- [ChallengeJudgement](Models#challengejudgement)
- [PeoplesJudgement](Models#peoplesjudgement)

## User

- [ ] Deadline - Stage 1

To manage all the information associated with an authenticated user.

### DB Table Schema

Attribute                         | Type
----------------------------------|--------------------------
id                                | integer
email                             | string  (default: '')
full_name                         | string  (default: '')
preferred_name                    | string
organisation_name                 | string
phone_number                      | string
google_img                        | string
preferred_img                     | string
dietary_requirements              | text
tshirt_size                       | string
twitter                           | string
mailing_list                      | boolean (default: false)
challenge_sponsor_contact_place   | boolean (default: false)
challenge_sponsor_contact_enter   | boolean (default: false)
my_project_sponsor_contact        | boolean (default: false)
me_govhack_contact                | boolean (default: false)
how_did_you_hear                  | text
[banking_details]                 | [multiple]
[flight_preferences]              | [multiple]
[room_share_preferences]          | [multiple]
[devise_attributes]               | [multiple]
[omniauth_attributes]             | [multiple]

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------------------------
full_name               |  max length | MAX_FULL_NAME_LENGTH
preferred_name          |  max length | MAX_FULL_NAME_LENGTH
organisation_name       |  max length | MAX_FULL_NAME_LENGTH
phone_number            |  max length | PHONE_NUMBER_LENGTH
preferred_img           |  values     | GovHack, Google, Gravitar
dietary_requirements    |  max length | MAX_TEXT_LENGTH
t-shirt_size            |  values     | S, M, L, etc
user_id, entity instance|  unique     | true
how_did_you_hear        |  max length | MAX_TEXT_LENGTH

### Associations

- One User can have many Assignments.
- One User can have many Registrations.
- One User can have one GovHackImg attached.
  - As an asset in an external storage platform (AWS S3)

#### Possible Assignments

Assignment       | Title             
-----------------|-------------------
Competition      | GovHack Management Team
Competition      | Admin
Competition      | Competition Director
Competition      | Sponsorship Director
Competition      | Chief Judge
Competition      | GovHack Volunteer  
Competition      | VIP
Competition      | Participant
Region           | Region Director
Region           | Region Support
Event            | Event Host
Event            | Event Support
TeamProject      | Team Captain
TeamProject      | Team Member
Sponsor          | Sponsor Contact
Challenge        | Judge

#### Permissions

##### For Unauthenticated User Instance

Title                   | Create  | Update | Read  | Destroy  
------------------------|---------|--------|-------|---------
GovHack Management Team |   :o:   |   :o:  |   :o: |  :o:

##### For Authenticated User Instance

Title                   | Create  | Update | Read  | Destroy  
------------------------|---------|--------|-------|---------
(Authenticated User)    |   :o:   |   :o:  |   :o: |  :o:
Admin                   |   :o:   |   :o:  |   :o: |  :o:

## Assignment

- [ ] Deadline - Stage 1

To denote the positions and permissions of different users on the platform.

### DB Table Schema

Attribute         | Type
------------------|---------
id                | integer
user_id           | integer
assignable_type   | string
assignable_id     | integer
title             | string

### Validations

Attribute    | Constraint  | Value
-------------|-------------|---------------------------------------------
title        |  presence   | true
title        |  values     | (see Possible Assignments in the User Model)

### Associations

- One Assignment has only one User.
  - Dependant: Destroy
- One Assignment has only one Entity.

## Competition

- [ ] Deadline - Stage 1

To store information pertaining to a competition and act as record of
steak holder participation by serving as a point of assignment that can be read
on the whole platform.

### DB Table Schema

Attribute  | Type
-----------|-----
id         | integer
year       | integer

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
year                    | validity    | DateTime

### Associations

- One Competition can have many Assignments as assignable.
- One Competition can have many Checkpoints.
- One Competition can have many Criteria.
- One Competition can have many Datasets.
- One Competition can have many Sponsorships.

#### Possible Assignments

- GovHack Management Team    
- Competition Director       
- Sponsorship Director       
- Chief Judge                
- VIP                        
- GovHack Volunteer          
- Participant                

### Permissions

#### For the Competition Instance

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
(Admin)                 |  :o:   |        |       |  
GovHack Management Team |        |   :o:  |       |  
Competition Director    |        |   :o:  |       |  
(Public User)           |        |        |  :o:  |  

#### For Assignments to the Instance as GovHack Management Team

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
(Admin)                 |   :o:  |   :o:  |  :o:  |  
GovHack Management Team |   :o:  |   :o:  |  :o:  |   

#### For Assignments to the Competition Instance as Competition Director AND
#### For Assignments to the Competition Instance as Sponsorship Director AND
#### For Assignments to the Competition Instance as Chief Judge AND
#### For Assignments to the Competition Instance as VIP AND
#### For Assignments to the Competition Instance as GovHack Volunteer

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |   :o:  |   :o:  |  :o:  |  

#### For Assignments to the Competition Instance as Participant

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |   :o:  |   :o:  |  :o:  |  
(Authenticated User)    |   :o:  |        |       |  

#### For the Checkpoint Instances Belonging to the Competition Instance

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |  :o:   |   :o:  |       |  
Competition Director    |  :o:   |   :o:  |       |  
(Public User)           |        |        |  :o:  |  

#### For Criterion Instances Belonging to the Competition Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |   
Competition Director    | :o:     | :o:    |       |
Chief Judge             | :o:     | :o:    |       |

## Checkpoint

To store information on the deadlines for Competition Challenges.

### DB Table Schema

Attribute      | Type
---------------|---------
id             | integer
competition_id | integer
end_time       | date-time

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
end_time                | validity    | DateTime

### Associations

- One Checkpoint can have only one Competition.

## Region

- [ ] Deadline - Stage 1

To record region information and act as placeholder to define relationships
between entities.

### DB Table Schema

Attribute       | Type
----------------|---------
id              | integer
name            | string
parent_id       | integer
time_zone       | string

### Validations

Attribute               | Constraint             | Value
------------------------|------------------------|----------
name                    | max length             | MAX_LOCATION_NAME_LENGTH
name                    | uniqueness             | true
time_zone               | values                 | [see Australian Time Zones below]

#### Australian Time Zones

- (GMT+08:00) Perth
- (GMT+08:45) Australia/Eucla
- (GMT+09:30) Adelaide
- (GMT+09:30) Australia/Broken_Hill
- (GMT+09:30) Darwin
- (GMT+10:00) Australia/Currie
- (GMT+10:00) Australia/Lindeman
- (GMT+10:00) Brisbane
- (GMT+10:00) Canberra
- (GMT+10:00) Hobart
- (GMT+10:00) Melbourne
- (GMT+10:00) Sydney
- (GMT+10:30) Australia/Lord_Howe
- (GMT+11:00) Antarctica/Macquarie

### Associations

- One Region can have many Assignments as Assignable.
- One Region can have many child Regions.
- One Region can have many Events.
- One Region can have many Datasets.
- One Region can have many Challenges.
- One Region can have many Sponsorships as sponsorable.

#### Possible Assignments

- Region Director
- Region Support

### Permissions

#### For the Region Instance AND
#### For Assignments to the Region Instance as Region Director AND
#### For Assignments to the Region Instance as Region Support

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

#### For the Challenge Instances Belonging to the Region Instance (approval only)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Competition Director    |         |   :o:  |       |  
(Public User)           |         |        |  :o:  |

#### For the Challenge Instances Belonging to the Region Instance (remaining)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Competition Director    |   :o:   |   :o:  |       |  
Region Director         |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |

#### For the ChallengeCriterion Instances Belonging to the Challenge Instance Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Competition Director    |   :o:   |   :o:  |       |  
Region Director         |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |

#### For the Event Instances Marked as National Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

#### For Event Instances Marked as State Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

#### For Event Instances Marked as Competition Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
Event Hosts             |         |   :o:  |       |  
Event Support           |         |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

#### For Dataset Instances Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |  
Region Directors        | :o:     | :o:    |       |  
Region Support          | :o:     | :o:    |       |
Sponsor Contacts        | :o:     | :o:    |       |
(Public User)           |         |        | :o:   |

## Event

- [ ] Deadline - Stage 1

To manage information concerning all competition events.

### DB Table Schema

Attribute         | Type
------------------|---------
id                | integer
region_id         | integer
competition_id    | integer
name              | string
category_type     | string
registration_type | string
capacity          | integer
email             | string
twitter           | string
address           | text
accessibility     | text
youth_support     | text
parking           | text
public_transport  | text
operation_hours   | text
catering          | text
lat               | float
long              | float
video_url         | string
start_time        | date-time
end_time          | date-time
approval          | boolean (default: true)

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | MAX_LOCATION_NAME_LENGTH
category_type           | values      | [see Event Category Types below]
registration_type       | values      | [see Registration Types below]
capacity                | max length  | MAX_ATTENDANCE_CAPACITY
email                   | validity    | VALID_EMAIL_REGEX
twitter                 | max length  | MAX_TWITTER_LENGTH
accessibility           | max length  | MAX_TEXT_LENGTH
youth_support           | max length  | MAX_TEXT_LENGTH
parking                 | max length  | MAX_TEXT_LENGTH
public_transport        | max length  | MAX_TEXT_LENGTH
operation_hours         | max length  | MAX_TEXT_LENGTH
catering                | max length  | MAX_TEXT_LENGTH
video_url               | max length  | MAX_URL_LENGTH

#### Event Category Types

- Competition
- State Connections
- State Awards
- National Awards

#### Event Registration Types

- Open
- Open Invitation
- Invitations Only

### Associations

- One Event can have many Assignments as assignable.
- One Event can have only one Region.
- One Event can have only one Competition.
- One Event can have many PromoCodes.
- One Event can have only one Sponsorship through sponsorable.
- One Event can have many Registrations.

#### Possible Assignments

- Event Hosts
- Event Support

### Permissions

#### For National Event (Open and Open Invite) Instance's Registration Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |

#### For National Event (Invite Only) Instance's Registration Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  

#### For National Event Instance's Invitation Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  

#### For State Event (Open and Open Invite) Instance's Registration Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |  
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |

#### For State Event (Invite Only) Instance's Registration Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |  

#### For State Event Instance's Invitation Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  
Region Directors        |   :o:   |        |  :o:  |  
Region Support          |   :o:   |        |  :o:  |  

#### For Competition Event (Open and Open Invite) Instance's Registration Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |
Event Host              |   :o:   |   :o:  |  :o:  |
Event Support           |   :o:   |   :o:  |  :o:  |
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |   

#### For Competition Event (Invite Only) Instance's Registration Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |
Event Hosts             |   :o:   |   :o:  |  :o:  |
Event Support           |   :o:   |   :o:  |  :o:  |

#### For Competition Event Instance's Invitation Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  
Region Directors        |   :o:   |        |  :o:  |  
Region Support          |   :o:   |        |  :o:  |  
Event Hosts             |   :o:   |        |  :o:  |
Event Support           |   :o:   |        |  :o:  |

## PromoCode

### DB Table Schema

Attribute     | Type
--------------|---------
id            | integer
event_id      | integer
entry         | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
entry                   | presence    | true

### Associations

- One PromoCode has only one Event.

## Registration

- [ ] Deadline - Stage 1

### DB Table Schema

Attribute     | Type
--------------|---------
id            | integer
event_id      | integer
assignment_id | integer
time_notified | date-time
status        | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
status                  | values      | [see Possible Statuses below]
time_notified           | DateTime    | true

#### Possible Statuses

- Pending
- Intending
- Non Attending
- Attended

### Associations

- One Registration has only one Event.
- One Registration has only one Assignment.
- One Registration can have many Invitations.

## Invitation

A way to keep track of e-mail invites sent to an Event Registration.

### DB Table Schema

Attribute     | Type
--------------|---------
id            | integer
issuer_id     | integer
attendance_id | integer
status        | string
email         | text

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
email                   | max length  | MAX_TEXT_LENGTH
status                  | values      | sent, pending

### Associations

- One Invitation has only one Assignment.
  - the issuing assignment (see relevant event permissions).
- One Invitation has only one Registration.

## Sponsor

- [ ] Deadline - Stage 1

To hold information on organisations sponsoring competition regions.

### DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
competition_id   | integer
name             | string
description      | text
website          | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | MAX_FULL_NAME_LENGTH
description             | max length  | MAX_TEXT_LENGTH
website                 | max length  | MAX_URL_LENGTH

#### Possible Assignments

- Sponsor Contact   

### Associations

- One Sponsor can have many Assignments as assignable.
- One Sponsor can have one Logo attached.
  - As an asset in an external storage platform (AWS S3)

### Permissions

#### For a Sponsor Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |  
Region Directors        | :o:     | :o:    |       |  
Sponsorship Director    | :o:     | :o:    |       |  
Sponsor Contact         |         | :o:    |       |  

#### For a Sponsor Instance's Sponsorship Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |         | :o:    |       |  

## Sponsorship

- [ ] Deadline - Stage 1

To detail a Sponsor's patronage of a particular region.

### DB Table Schema

Attribute           | Type
--------------------|---------
id                  | integer
sponsor_id          | integer
sponsorship_type_id | integer
sponsorable_type    | string
sponsorable_id      | integer
approved            | boolean (default: false)

### Associations

- One Sponsorship can have only one Sponsor.
- One Sponsorship can have only one sponsorable.
  - see Sponsorable Types below
- One Sponsorship can have only one Competition.
- One Sponsorship can have only one SponsorshipType

#### Sponsorable Types

- Region
- Event

### Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    | :o:   |  
Sponsorship Director    | :o:     | :o:    | :o:   |  

## SponsorshipType

To record the names of Sponsorship groups and the order which they appear in
the sponsors list in events and regions.

### DB Table Schema

Attribute      | Type
---------------|---------
id             | integer
competition_id | integer
name           | integer
order          | integer

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | MAX_STRING_LENGTH
name                    | unique      | true
order                   | unique      | true

### Associations

- One SponsorshipType can have many Sponsorships.

### Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    | :o:   |  
Sponsorship Director    | :o:     | :o:    | :o:   |  

## EventPartnership

To document an instance where a sponsor has entered a relationship with an
event.

### DB Table Schema

Attribute      | Type
---------------|---------
id             | integer
event_id       | integer
sponsor_id     | integer
approved       | boolean

### Associations

- One EventPartnership must have only one Sponsor
- One EventPartnership must have only one Event

### Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    | :o:   |  
Sponsorship Director    | :o:     | :o:    | :o:   |  

## TeamProject

To act as a central location for all things to do with a team's works.

### DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
event_id         | integer
status           | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
status                  | values      | [active, non-active]

### Associations

- One TeamProject has one Event
- One TeamProject has many TeamProjectVersions
- One TeamProject has many TeamProjectDatasets
- One TeamProject has many Submissions.

#### Possible Assignments

- Team Captain
- Team Member

### Permissions

#### For the TeamProject Instance AND
#### For the TeamProject Instance's TeamProjectVersion Instances AND
#### For the TeamProject Instance's Submission Instances AND
#### For the TeamProject Instance's TeamProjectDataset Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Team Captain            | :o:     | :o:    |       |
Team Member             | :o:     | :o:    |       |
(Public User)           |         |        |  :o:  |

## TeamProjectVersion

To store all information concerning a TeamProject.

### DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
title            | string
thumbnail        | string
high_res_img     | string
description      | text
data_story       | text
source_code_url  | string
video_url        | string
homepage_url     | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
title                   | max length  | MAX_STRING_LENGTH
description             | max length  | MAX_TEXT_LENGTH
data_story              | max length  | MAX_TEXT_LENGTH
source_code_url         | max length  | MAX_URL_LENGTH
video_url               | max length  | MAX_URL_LENGTH
homepage_url            | max length  | MAX_URL_LENGTH

### Associations

- One TeamProjectVersion has only one TeamProject
- One TeamProjectVersion has many thumbnails
  - As an asset in an external storage platform (AWS S3)
- One TeamProjectVersion has many high_res_img
  - As an asset in an external storage platform (AWS S3)

## TeamProjectDataset

To store the datasets utilised by a team project.

### DB Table Schema

Attribute          | Type
-------------------|---------
id                 | integer
team_project_id    | integer
name               | string
description        | text
description_of_use | text
url                | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
title                   | max length  | MAX_STRING_LENGTH
description             | max length  | MAX_TEXT_LENGTH
description_of_use      | max length  | MAX_TEXT_LENGTH
url                     | max length  | MAX_URL_LENGTH

### Associations

- One TeamProjectDataset has only one TeamProject.

## Submission

To store a record of a TeamProject entry into a Challenge at a particular
Checkpoint.

### DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
team_project_id  | integer
challenge_id     | integer
checkpoint_id    | integer
justification    | text
eligible         | boolean

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
justification           | max length  | MAX_TEXT_LENGTH

### Associations

- One Submission has only one TeamProject.
- One Submission has only one Challenge.
- One Submission has only one Checkpoint.

## Challenge

To store information on a regional challenges and manage its associated
entities.

### DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
region_id        | integer
competition_id   | integer
name             | string
short_desc       | text
long_desc        | text
eligibility      | text
img_url          | string
video_url        | string
data_set_url     | string
approved         | boolean

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | MAX_STRING_LENGTH
short_desc              | max length  | MAX_TEXT_LENGTH
long_desc               | max length  | MAX_TEXT_LENGTH
eligibility             | max length  | MAX_TEXT_LENGTH
img_url                 | max length  | MAX_URL_LENGTH
video_url               | max length  | MAX_URL_LENGTH
data_set_url            | max length  | MAX_URL_LENGTH

### Associations

- One Challenge has only one Region.
- One Challenge can have many Assignments as assignable.

#### Possible Assignments

- Judge

## ChallengeCriterion

To store alternate descriptions of a Criterion relevant to a particular
Challenge.

### DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
challenge_id     | integer
criteria_id      | integer
description      | text

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
description             | max length  | MAX_TEXT_LENGTH

### Associations

- One ChallengeCriterion can have only one Challenge.
- One ChallengeCriterion can have only one Criterion.

## Dataset

To store details of regional datasets used throughout a competition.

### DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
region_id        | integer
competition_id   | integer
name             | string
url              | string
description      | text

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | MAX_STRING_LENGTH
url                     | max length  | MAX_URL_LENGTH
description             | max length  | MAX_TEXT_LENGTH

### Associations

- One Dataset has only one Region.
- One Dataset has only one Competition.

## Criterion

To store details pertaining of Competition criteria for a competition.

### DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
competition_id   | integer
description      | text
category         | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
category                | values      | people's choice, regional challenge
description             | max length  | MAX_TEXT_LENGTH

### Associations

- One Criterion can have only one Competition.
- One Criterion can have many ChallengeCriteria.

## ChallengeJudgement

To store the results of a Judges judgement for a particular submission in a
particular challenge.

### DB Table Schema

Attribute              | Type
-----------------------|---------
id                     | integer
submission_id          | integer
assignment_id          | integer
challenge_criteria_id  | integer
score                  | integer

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|--------------------------
score                   | range       | MIN_SCORE ... MAX_SCORE

### Associations

- One ChallengeJudgement has only one Submission Instance.
- One ChallengeJudgement has only one Assignment Instance.
  - The Judge's Assignment to the Challenge
- One ChallengeJudgement has only one ChallengeCriterion Instance.

## PeoplesJudgement

To store the results of a Participant's judgement for a particular team project
in a particular challenge.

### DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
team_project_id  | integer
assignment_id    | integer
criteria_id      | integer
score            | integer

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|--------------------------
score                   | range       | MIN_SCORE ... MAX_SCORE

### Associations

- One PeoplesJudgement has only one TeamProject Instance.
- One PeoplesJudgement has only one Assignment Instance.
  - The Participant's Assignment to the Competition.
- One Judgement has only one Criterion Instance.

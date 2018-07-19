# Models

## User

- [ ] Deadline - Stage 1

To manage all the information associated with an authenticated user.

Attribute                         | Type
----------------------------------|--------------------------
id                                | integer
email                             | string  
full_name                         | string  
preferred_name                    | string
google_img                        | string
govhack_img                       | string
gravitar_img                      | string
preferred_img                     | string
dietary_requirements              | text
t-shirt_size                      | string
twitter_handle                    | string
mailing_list                      | boolean (default: false)
challenge_sponsor_contact_place   | boolean (default: false)
challenge_sponsor_contact_enter   | boolean (default: false)
my_project_sponsor_contact        | boolean (default: false)
me_govhack_contact                | boolean (default: false)
[banking_details]                 | [multiple]
[flight_preferences]              | [multiple]
[room_share_preferences]          | [multiple]
[devise_attributes]               | [multiple]
[omniauth_attributes]             | [multiple]

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
full_name               |  max length | :question:
preferred_name          |  max length | :question:
email                   |  validity   | VALID_EMAIL_REGEX
preferred_img           |  values     | GovHack, Google, Gravitar
dietary_requirements    |  max length | :question:
t-shirt_size            |  values     | S, M, L, etc
user_id, entity instance|  unique     | true

### Associations

- One User can have many Feedbacks
- One User can have many Assignments
- One User can have many Attendances

#### Possible Assignments

Assignment       | Title             
-----------------|-------------------
Competition      | GovHack Management Team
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

#### For User Instance Unauthenticated

Title                   | Create  | Update | Read  | Destroy  
------------------------|---------|--------|-------|---------
GovHack Management Team |   :o:   |   :o:  |   :o: |  :o:

#### For User Instance Authenticated

Title                   | Create  | Update | Read  | Destroy  
------------------------|---------|--------|-------|---------
(Authenticated User)    |   :o:   |   :o:  |   :o: |  :o:

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignment Permissions Framework.

:exclamation: @Cruion more of a discussion needed about notifications in the
system and when people will need to provide more information.

## Assignment

- [ ] Deadline - Stage 1

To denote the positions and permissions of different users on the platform.

Attribute         | Type
------------------|---------
id                | integer
user_id           | integer
assignable_type   | string
assignable_id     | integer
title             | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
title                   |  values     | [various]

### Associations

- One Assignment has only one User.
  - Dependant: Destroy
- One Assignment has only one Entity.

## Feedback

- [ ] Deadline - Stage 1

To record such information from users as,
- 'How did you hear about us?'.
- 'What did you think of the competition?'.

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

- One Feedback will have only one User.
  - Dependant: Destroy

:question: What is the policy around retaining or not retaining a User's
feedback once a user has been destroy?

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

Attribute               | Constraint  | Value
------------------------|-------------|----------
start_time              | validity    | DateTime
end_time                | validity    | DateTime

### Associations

- One Competition can have many Assignments as assignable
- One Competition can have many Checkpoints

#### Possible Assignments to a Competition Instance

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
#### For Assignments to the Competition Instance as GovHack Volunteer

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |   :o:  |   :o:  |  :o:  |  

#### For Assignments to the Competition Instance as Participant

Title                   | Create | Update | Read  | Destroy
------------------------|--------|--------|-------|--------
GovHack Management Team |   :o:  |   :o:  |  :o:  |  
(Authenticated User)    |   :o:  |        |       |  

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

#### For Criteria Instances Belonging to the Competition Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |   
Competition Director    | :o:     | :o:    |       |
Chief Judge             | :o:     | :o:    |       |

## Checkpoint

To store information on the deadlines for Competition Challenges.

Attribute      | Type
---------------|---------
id             | integer
competition_id | integer
end_time       | datetime

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
end_time                | validity    | DateTime

### Associations

- One Checkpoint can have only one Competition

## Region

- [ ] Deadline - Stage 1

To record region information and act as placeholder to define relationships
between entities.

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

### Associations

- One Region can have many Assignments as Assignable.
- One Region can have many child Regions.
- One Region can have many Events.
- One Region can have many DataSets.
- One Region can have many Challenges.
- One Region can have many Sponsorships.

#### Possible Assignments To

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

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

#### For the Challenge Instances Belonging to the Region Instance (approval only)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Competition Director    |         |   :o:  |       |  
(Public User)           |         |        |  :o:  |

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

#### For the Challenge Instances Belonging to the Region Instance (remaining)

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Competition Director    |   :o:   |   :o:  |       |  
Region Director         |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

#### For the ChallengeCriteria Instances Belonging to the Challenge Instance Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Competition Director    |   :o:   |   :o:  |       |  
Region Director         |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

#### For the Event Instances Marked as National Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

#### For Event Instances Marked as State Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

#### For Event Instances Marked as Local Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Region Directors        |   :o:   |   :o:  |       |  
Region Support          |   :o:   |   :o:  |       |  
Event Hosts             |         |   :o:  |       |  
Event Support           |         |   :o:  |       |  
(Public User)           |         |        |  :o:  |  

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

### For DataSet Instances Belonging to the Region Instance

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |  
Region Directors        | :o:     | :o:    |       |  
Region Support          | :o:     | :o:    |       |
Sponsor Contacts        | :o:     | :o:    |       |
(Public User)           |         |        | :o:   |

:grey_exclamation: Parenthesis around a title means it sits outside the
Assignments Permissions framework.

## Event

- [ ] Deadline - Stage 1

To manage information concerning all competition events.

Attribute         | Type
------------------|---------
id                | integer
region_id         | integer
competition_id    | integer
name              | string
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

### Associations

- One Event can have many Assignments as Assignable.
- One Event can have only one Region.
- One Event can have only one Competition.

#### Possible Assignments To

- Event Hosts
- Event Support

### Permissions

#### For National Event (Open and Open Invite) Instance's Attendance Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |

#### For National Event (Invite Only) Instance's Attendance Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  

#### For National Event Instance's Invitation Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  

#### For State Event (Open and Open Invite) Instance's Attendance Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |  
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |

#### For State Event (Invite Only) Instance's Attendance Instances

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

#### For Local Event (Open and Open Invite) Instance's Attendance Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |  :o:  |  
Region Directors        |   :o:   |   :o:  |  :o:  |  
Region Support          |   :o:   |   :o:  |  :o:  |
Event Hosts             |   :o:   |   :o:  |  :o:  |
Event Support           |   :o:   |   :o:  |  :o:  |
VIP                     |   :o:   |   :o:  |  :o:  |
Participant             |   :o:   |   :o:  |  :o:  |   

#### For Local Event (Invite Only) Instance's Attendance Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  
Region Directors        |   :o:   |        |  :o:  |  
Region Support          |   :o:   |        |  :o:  |  
Event Hosts             |   :o:   |        |  :o:  |
Event Support           |   :o:   |        |  :o:  |

#### For Local Event Instance's Invitation Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |        |  :o:  |  
Region Directors        |   :o:   |        |  :o:  |  
Region Support          |   :o:   |        |  :o:  |  
Event Hosts             |   :o:   |        |  :o:  |
Event Support           |   :o:   |        |  :o:  |

## Attendance

- [ ] Deadline - Stage 1

Attribute     | Type
--------------|---------
id            | integer
assignment_id | integer
date_notified | datetime
status        | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
status                  | values      | Intending, Non-attending, Attended

### Associations

- One Attendance has only one Assignment.

## Invitation

A way to keep track of e-mail invites sent to a User of any type.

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

## Sponsor

- [ ] Deadline - Stage 1

To hold information on organisations sponsoring competition
entities.

Attribute        | Type
-----------------|---------
id               | integer
name             | string
logo             | string
description      | text
url              | string

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | :question:

#### Possible Assignments To

- Sponsor Contact   

### Associations

- One Sponsor can have many Assignments as assignable.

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

Attribute     | Type
--------------|---------
id            | integer
region_id     | integer
sponsor_id    | integer

### Associations

- One Sponsorship can have only one Sponsor.
  - Dependant Destroy.
- One Sponsorship can have only one Region.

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

### Associations

- One TeamProject has many Assignments as assignable.
- One TeamProject has many Submissions.

#### Possible Assignments To

- Team Captain
- Team Member

### Permissions

#### For the TeamProject Instance and its Corresponding Submission Instances

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
Team Captain            | :o:     | :o:    |       |
Team Member             | :o:     | :o:    |       |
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
eligible         | boolean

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
name                    | max length  | :question:
short_desc              | max length  | :question:
long_desc               | max length  | :question:
eligibility             | max length  | :question:
img_url                 | max length  | :question:
video_url               | max length  | :question:
data_set_url            | max length  | :question:

### Associations

- One Challenge has only one Region.
- One Challenge can have many Assignments as assignable.

#### Possible Assignments To

- Judge

## ChallengeCriteria

Attribute        | Type
-----------------|---------
id               | integer
challenge_id     | integer
criteria_id      | integer
description      | text

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
description             | max length  | :question:

### Associations

- One ChallengeCriteria can have only one Challenge.
- One ChallengeCriteria can have only one Criteria.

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

- One DataSet has only one Region
- One DataSet can have...

:question: @Cruion need to clarify once gain how the DataSets fit in,

## Criteria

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
description             | max length  | :question:

### Associations

- One Criteria instance can have only one Competition instance.
- One Criteria instance can have many ChallengeCriteria instances.

## ChallengeJudgement

Attribute              | Type
-----------------------|---------
id                     | integer
submission_id          | integer
assignment_id          | integer
challenge_criteria_id  | integer
score                  | integer

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
score                   | range       | 1-10

### Associations

- One ChallengeJudgement has only one Submission Instance.
- One ChallengeJudgement has only one Assignment Instance.
  - The Judge's Assignment to the Challenge
- One ChallengeJudgement has only one ChallengeCriteria Instance.

## PeoplesJudgement

Attribute        | Type
-----------------|---------
id               | integer
team_project_id  | integer
assignment_id    | integer
criteria_id      | integer
score            | integer

### Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
score                   | range       | 1-10

### Associations

- One PeoplesJudgement has only one TeamProject Instance.
- One PeoplesJudgement has only one Assignment Instance.
  - The Participant's Assignment to the Competition.
- One Judgement has only one Criteria Instance.

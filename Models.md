# Model Design and Policies

## User

- [ ] Deadline - Stage 1

To be implemented by the Devise Gem + other specified attributes required to
meet specification.

Attribute    | Type
-------------|-----
id           | integer
email        | string
mailing_list | boolean  

+ Devise Attributes
+ Onmiauth Attributes
+ Timestamps

### Policies

#### GovHackAuthentication

- [ ] Deadline - Stage 1

New users can register with an e-mail and password. This will be managed by
the Devise Gem with the below configuration options specified in implementation.

Users will then by able to sign in with the same e-mail and password.

#### GoogleAccountAuthentication

- [ ] Deadline - Stage 1

This will be implemented with Omniauth.

Users will be able to both sign in and sign up with Google.

##### Future

Using Omniauth this can easily be extended to include other providers.

#### TermsAndConditions

- [ ] Deadline - Stage 1

Terms and conditions will be pulled from a static location and will not be
saved on the system.

#### GovHackMailingList

- [ ] Deadline - Stage 1

The system will record whether the user wishes to be added to the GovHack
mailing list.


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

To manage information concerning all competition events.

Attribute       | Type
----------------|---------
id              | integer
region_id       | integer
capacity        | integer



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

# User Split

## Current Models

### User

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
accepted_terms_and_conditions     | boolean
registration_type                 | string
parent_guardian                   | string
request_not_photographed          | boolean
data_cruncher                     | boolean
coder                             | boolean
creative                          | boolean
facilitator                       | boolean
bsb                               | string
acc_number                        | string
acc_name                          | string
branch_name                       | string
[devise_attributes]               | [multiple]

## Proposed Models

### Placeholder

Attribute                         | Type
----------------------------------|-------------
id                                | integer
email                             | string
title                             | string

### Bank Account

Attribute                         | Type
----------------------------------|-------------
id                                | integer
user_id                           | integer
bsb                               | string
acc_number                        | string
acc_name                          | string
branch_name                       | string

To store details of regional datasets used throughout a competition.

## DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
region_id        | integer
competition_id   | integer
name             | string
url              | string
description      | text

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
name                    | max length  | MAX_STRING_LENGTH
url                     | max length  | MAX_URL_LENGTH
description             | max length  | MAX_TEXT_LENGTH

## Associations

- One DataSet has only one Region.
- One DataSet has only one Competition.

## Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team | :o:     | :o:    |       |  
Region Directors        | :o:     | :o:    |       |  
Region Support          | :o:     | :o:    |       |
Sponsor Contacts        | :o:     | :o:    |       |
(Public User)           |         |        | :o:   |

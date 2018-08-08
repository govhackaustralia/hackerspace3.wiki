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

- One Dataset has only one Region.
- One Dataset has only one Competition.

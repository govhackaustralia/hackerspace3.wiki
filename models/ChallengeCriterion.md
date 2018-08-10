To store alternate descriptions of a Criterion relevant to a particular
Challenge.

## DB Table Schema

Attribute        | Type
-----------------|---------
id               | integer
challenge_id     | integer
criteria_id      | integer
description      | text

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
description             | max length  | MAX_TEXT_LENGTH

## Associations

- One ChallengeCriterion can have only one Challenge.
- One ChallengeCriterion can have only one Criterion.

## Permissions

Title                   | Create  | Update | Read  | Destroy
------------------------|---------|--------|-------|--------
GovHack Management Team |   :o:   |   :o:  |       |  
Competition Director    |   :o:   |   :o:  |       |  
Region Director         |   :o:   |   :o:  |       |  
(Public User)           |         |        |  :o:  |

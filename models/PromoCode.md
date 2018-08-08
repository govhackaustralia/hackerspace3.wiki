# PromoCode

## DB Table Schema

Attribute     | Type
--------------|---------
id            | integer
event_id      | integer
entry         | string

## Validations

Attribute               | Constraint  | Value
------------------------|-------------|----------
entry                   | presence    | true

## Associations

- One PromoCode has only one Event.

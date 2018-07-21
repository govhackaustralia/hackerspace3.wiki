# Policies

## GovHackAuthentication

- [ ] Deadline - Stage 1

This will be implemented with Devise.

## GoogleAccountAuthentication

- [ ] Deadline - Stage 1

This will be implemented with Omniauth.


## PictureOrder

- [ ] Deadline - Stage 1

If none is specified, a User's ProfilePic should be chosen in the below order of
priority.

1. Google
1. GovHack
1. Gravatar

## Waitlist

Attendees will be counted based on when they changed their status to
'Intending'.

The number of Attendances registered as Intendings will be counted and those who
fall outside of the capacity count of the venue will be put on the waitlist.

:grey_exclamation: For this reason, it is very important that a User's
Assignment's title not be amended from anything to 'Participant' as this would
potentially push a previously accepted and notified participant into the
waitlist.

### Viewing Policy

If a Participant has an Attendance set to 'Pending' they have a
MAX_DECISION_TIME in which to amend their status to 'Intending' before their
'place' is potentially lost to someone else who registered their intention to
attend before.

### E-mail Newly accepted Attendees.

Waitlistees should be notified if they are removed from the waiting list.

## EventHide

An event will be public and visible by default but will be able to be hidden
by the GovHack Management Team.

## SponsorOrder

Sponsor's will be Ordered first in groups based on the SponsorshipType then
within groups by date created.

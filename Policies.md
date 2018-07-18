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

#### Waitlist

Attendees will be counted based on when they changed their status to
'Intending'.

The number of Intendings will be counted and those who fall outside of the
capacity count of the venue will be put on the waitlist.

:exclamation: For this reason, it is very important that a User's Assignment's
title not be changed from anything to Participant as this would potentially push
 a previously accepted and notified participant into the waitlist.

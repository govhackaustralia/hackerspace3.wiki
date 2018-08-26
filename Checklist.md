# Software Requirement Specification Checklist

This page is current as of 14th July 2018

Points to be completed before the next the deadline have a checkbox
next to them.

## Public (unauthenticated) users

- [x] Public users must be able to register accounts using a Google Account.
- [x] Public users must be able to register accounts using an email and password.
- [x] Public users must accept the terms and conditions during registration.
- [x] Public users must be given the option to consent to be added to the GovHack mailing list.
- [x] Public users must be able to login to accounts using a Google Account.
- [x] Public users must be able to login to accounts using an email and password.
- [x] Public users must be able to browse published projects.
- [x] Public users must be able to browse challenges.
- [x] Public users must be able to search/sort/filter/browse projects by location/challenge/title.
- [x] Public users must be able to browse events.
- [x] Public users must be able to browse data.
- [x] Public users must be able to search/sort/filter data by name/region/description.
- [ ] Public users must be able to register to attend National Events with a promo code.
- [x] Public users must be able to download CSV non sensitive versions of all projects.
- [x] Public users must be able to download CSV non sensitive versions of all challenges.
- [x] Public users must be able to download CSV non sensitive versions of all datasets.
- [x] Public users must be able to download CSV non sensitive versions of all event locations.

## Authenticated users

- [x] Authenticated users must be able to manage their account.
- [x] Authenticated users must be able to browse published projects.
- [x] Authenticated users must be able to browse challenges.
- [x] Authenticated users must be able to search/sort/filter/browse projects by location/challenge/title/favourite.
- [x] Authenticated users must be able to browse events.
- [x] Authenticated users must be able to browse data.
- [x] Authenticated users must be able to search/sort/filter data by name/region/description.
- [x] Authenticated users must be able to favourite a project.
- [x] Authenticated users must be able to unfavourite a project.
- [x] Authenticated users must be able to download CSV non sensitive versions of all projects.
- [x] Authenticated users must be able to download CSV non sensitive versions of all challenges.
- [x] Authenticated users must be able to download CSV non sensitive versions of all datasets.
- [x] Authenticated users must be able to download CSV non sensitive versions of all event locations.
- [x] Authenticated users must be able to register to attend an Event Location.
- [x] Authenticated users must be able to register to attend State Events with or without an invitation.
- [ ] Authenticated users must be able to register to attend National Events with an invitation.
- [ ] Authenticated users must be able to register to attend National Events with a promo code.
- [x] Authenticated users must be able to unregister from attending an event.
- [x] Authenticated users must be able to register to attend multiple events.
- [x] Authenticated users must be able to waitlist to attend an event if it is a capacity.
- [x] Authenticated users must be able to logout.

## Accounts
Note regarding must in following: the system must allow it however unless required, the field is not mandatory for users to save the account.

- [x] Accounts must record email address. Required.
- [x] Accounts must record a full name. Required.
- [x] Accounts must record a preferred name.
- [x] Accounts must record a profile picture.
- [x] Accounts must record social media handles. (Facebook, Twitter, LinkedIn).
- [x] Accounts must record ‘how did you hear about us’.
- [x] Accounts must record dietary requirements.
  - [x] Prompted as part of event registration process.
- [x] Accounts must record communication preferences. Default to none.
  - [x] Can be contacted by sponsors of a challenge if I am placed in a challenge.
  - [x] Can be contacted by sponsors of a challenge if I enter a challenge.
  - [x] Can be contacted by sponsors that are interested in my project.
  - [x] Can be contacted by GovHack.
  - [x] Consent to be added to the GovHack mailing list.
- [x] Accounts must record t-shirt size.
- [ ] Accounts must record bank details.
- [ ] Accounts must not ask for bank details unless triggered by GovHack Management Team.
- [ ] Accounts must be able to be set to ask for bank details by GovHack Management Team.
- [ ] Accounts must record travel information.
   - [ ] Full legal name
   - [ ] Departure Airport
   - [ ] Flight Preference
   - [ ] Room Share Preferences
- [ ] Accounts must not ask for travel information unless triggered by GovHack Management Team.
- [ ] Accounts must be able to be set to ask for travel information by GovHack Management Team.

## Increased Privileges

- [x] Accounts can be marked as GovHack Management Team.
- [x] Accounts can be marked as GovHack Volunteers.
- [x] Accounts can be marked as Sponsor Contacts.
- [x] Accounts can be marked as Judges.
- [x] Accounts can be marked as Sponsorship Director.
- [x] Accounts can be marked as Competition Director.
- [x] Accounts can be marked as Chief Judge.
- [x] Accounts can be marked as Region Directors.
- [x] Accounts can be marked as Region Support.
- [x] Accounts can be marked as Event Host.
- [x] Accounts can be marked as Event Support.
- [x] Accounts can have Increased Permissions removed.

## Projects
Note regarding must in following: the system must allow it however unless required, the field is not mandatory for users to save the project.

- [x] Projects must have a title. Required.
- [ ] Projects must have a thumbnail image.
- [ ] Projects must have a high resolution image.
   * Upload an image that best shows off your project. We’ll use this on our website, in any promotional materials and at the awards night - so choose well and provide a high-resolution image.
- [x] Projects must have a description.
   * Tell us about your project - why did you choose to build it, what does it do, who is it for, et cetera.
- [x] Project description must be written using Markdown.
- [x] Projects must have a data story.
   * Tell us about the data that you have reused and how you have reused it.
- [x] Project data story must be written using Markdown.
- [x] Projects must have a team.
- [x] Projects must be able to list datasets used.
   * Name and URL of 1 or more datasets used.
- [x] Projects must have a Region. Required.
   * Automatically filled based on team member make up. Where differences - give choice between.
- [x] Projects must have a Event Location. Required.
   * Automatically filled based on team member make up. Where differences - give choice between.
- [x] Projects must have up to five state/territory region challenges enter.
   * Ranked Checkboxes generated from region and national challenge lists.
- [x] Projects must have up to five national region challenges enter.
   * Ranked Checkboxes generated from region and national challenge lists.
- [ ] Projects must only be able to add a challenge to a ranked slot if the associated checkpoint in The Competition has not occurred.
- [ ] Projects must be able to remove a challenge after the associated checkpoint in The Competition has occurred.
- [x] For each challenge, projects must have a justification for why their entry meets the requirements of the challenge.
   * Not publically viewable.
- [x] Projects must have a source code URL.
- [x] Projects must have a video URL.
- [x] Projects must have a homepage URL
- [x] Projects must be able to be updated by any member of the team.
- [ ] Projects must be able to be updated until the competition closes.
- [x] Projects must store all history of updates.
- [x] Projects must store all edit times.
- [x] Projects must store all accounts that edit the project.

## Teams
Note regarding must in following: the system must allow it however unless required, the field is not mandatory for users to save the team.

- [x] Teams must have a name. Required.
- [x] Teams must have between 1 and 10 members. Required.
   - [x] The person creating the team is automatically part of the team.
   - [x] Not publically viewable.
- [x] Team members must be able to provisionally add new members by email address.
- [x] If no user is associated with the email address, the address will still be stored in case a user account is registered with this email address in the future.
- [x] Provisional team members must accept being part of the team before they are added to the team and able to edit the project.
- [x] Team members must be able to remove themselves from a team.
- [x] Teams must be able to nominate one member of the team as Team Captain. Required.
- [x] Details of the team members are pulled from their user account.

## Regions

- [x] Regions must be able to be created only by GovHack Management Team.
- [x] Regions must be able to be edited only by GovHack Management Team.
- [x] Regions must have a Name. Required.
   * National, Queensland, Northern Territory, etc.
- [x] Regions must be able to have a parent Region.
- [x] Regions must be able to have a child Region.
- [x] Regions must be able to be assigned Region Directors.
- [x] Regions must be able to be assigned Region Support.
- [x] Regions must be able to have a timezone offset.

## Challenges

- [x] Challenges must be able to be created by GovHack Management Team.
- [x] Challenges must be able to be created by Region Directors.
- [x] Challenges must be able to be created by the Competition Director.
- [x] Challenges must be able to be edited by GovHack Management Team.
- [x] Challenges must be able to be edited by Region Directors.
- [x] Challenges must be able to be edited by the Competition Director.
- [ ] Challenges must be able to be approved for publication by GovHack Management Team.
- [ ] Challenges must be able to be approved for publication by the Competition Director.
- [x] Challenges must have a name.
- [x] Challenges must have a Region.
- [x] Challenges must have a short description.
- [x] Challenges must have a long description.
- [ ] Challenges must have a image.
- [x] Challenges must have a video URL.
- [x] Challenges must have dataset field URLs.
- [x] Challenges must have an eligibility criteria description.
- [x] Challenges must have a Sponsor(s).
- [x] Challenges must be able to be assigned Judges.

## Sponsors

- [x] Sponsors must be able to be created by GovHack Management Team.
- [x] Sponsors must be able to be created by Region Directors.
- [x] Sponsors must be able to be created by Sponsorship Director.
- [x] Sponsors must be able to be edited by GovHack Management Team.
- [x] Sponsors must be able to be edited by Region Directors.
- [x] Sponsors must be able to be edited by Sponsorship Director.
- [x] Sponsors must be able to be edited by Sponsor Contacts.
- [ ] Sponsors must be able to be approved for publication by GovHack Management Team.
- [ ] Sponsors must be able to be approved for publication by Sponsorship Director.
- [x] Sponsors must have a name.
- [x] Sponsors must have a logo.
- [x] Sponsors must be able to be assigned Sponsor Contacts.
- [x] Sponsors must have a description.
- [x] Sponsors must have a URL.

## DataSets

- [x] DataSets must be able to be created by GovHack Management Team.
- [x] DataSets must be able to be created by Region Directors.
- [x] DataSets must be able to be created by Region Support.
- [ ] DataSets must be able to be created by Sponsor Contacts.
- [x] DataSets must be able to be edited by GovHack Management Team.
- [x] DataSets must be able to be edited by Region Directors.
- [x] DataSets must be able to be edited by Region Support.
- [ ] DataSets must be able to be edited by Sponsor Contacts.
- [x] DataSets must have a dataset URL.
- [x] DataSets must have a name.
- [x] DataSets must have a description.
- [x] DataSets must have a Region.
- [ ] DataSets must attempt to auto populate name and description from CKAN API.

## Event Locations

- [x] Event Locations must be able to be created by GovHack Management Team.
- [x] Event Locations must be able to be created by Region Directors.
- [x] Event Locations must be able to be created by Region Support.
- [x] Event Locations must be able to be edited by GovHack Management Team.
- [x] Event Locations must be able to be edited by their Region Directors.
- [x] Event Locations must be able to be edited by their Region Support.
- [x] Event Locations must be able to be edited by their Event Hosts.
- [x] Event Locations must be able to be edited by their Event Support.

- [x] Event Locations must have a Region. Required.
- [x] Event Locations must have a name. Required.
- [x] Event Locations must be able to be assigned Event Hosts.
- [x] Event Locations must be able to be assigned Event Support.
- [x] Event Locations must have an email address.
- [x] Event Locations must have a Twitter account.
- [x] Event Locations must have an address.
- [x] Event Locations must have accessibility information.
- [x] Event Locations must have youth support information.
- [x] Event Locations must have a capacity.
- [x] Event Locations must have parking information.
- [x] Event Locations must have public transport information.
- [x] Event Locations must have hours of operation information.
- [x] Event Locations must have catering information.
- [x] Event Locations must have geographical (Lat/Long) information.
- [x] Accounts with edit permissions must be able to view registered attending accounts.
- [ ] Accounts with edit permissions must be able to contact registered attending accounts.
- [x] Accounts with edit permissions must be able to add attendees without accounts.
- [x] Accounts must not be able to registered to attend if the attendees is at capacity. Instead they will be waitlisted.

## State Events (Connections / Awards)

- [x] State Events must be able to be created by GovHack Management Team.
- [x] State Events must be able to be created by Region Directors.
- [x] State Events must be able to be created by Region Support.
- [x] State Events must be able to be edited by GovHack Management Team.
- [x] State Events must be able to be edited by Region Directors.
- [x] State Events must be able to be edited by Region Support.

- [x] State Events must have a name. Required.
- [x] State Events must have a Region.
- [x] State Events must have a date.
- [x] State Events must have an address.
- [x] State Events must have accessibility information.
- [x] State Events must have youth support information.
- [x] State Events must have a capacity limit.
- [x] State Events must have parking information.
- [x] State Events must have public transport information.
- [x] State Events must have hours of operation information and timezone
- [x] State Events must have catering information.
- [x] State Events must have geographical (Lat/Long) information.
- [x] State Events must have a registration setting. Required.
   * Open
   * Open and Invitations
   * Invitations Only

- [x] Accounts with edit permissions must be able to view registered attending accounts.
- [ ] Accounts with edit permissions must be able to contact registered attending accounts.
- [ ] Accounts with edit permissions must be able to invite accounts.
- [x] Accounts with edit permissions must be able to add attendees without accounts.

- [ ] Accounts must not be able to be registered to attend if the attendees is at capacity. Instead they will be waitlisted.

## National Events (Red Carpet Awards)

- [x] National Events must be able to be created by GovHack Management Team.
- [x] National Events must be able to be edited by GovHack Management Team.

- [x] National Events must have a name. Required.
- [x] National Events must have a Region.
- [x] National Events must have a date.
- [x] National Events must have an address.
- [x] National Events must have accessibility information.
- [x] National Events must have youth support information.
- [x] National Events must have a capacity.
- [x] National Events must have parking information.
- [x] National Events must have public transport information.
- [x] National Events must have hours of operation information.
- [x] National Events must have catering information.
- [x] National Events must have geographical (Lat/Long) information.
- [ ] National Events must have flight options to.
- [ ] National Events must have flight options from.

- [x] Accounts with edit permissions must be able to view registered attending accounts.
- [ ] Accounts with edit permissions must be able to contact registered attending accounts.
- [ ] Accounts with edit permissions must be able to invite accounts.
- [x] Accounts with edit permissions must be able to add attendees without accounts.

- [x] Accounts must not be able to registered to attend if the attendees is at capacity. Instead they will be waitlisted.

## Judging Criteria

- [x] Judging Criteria must be able to be created by GovHack Management Team.
- [x] Judging Criteria must be able to be created by Competition Director.
- [ ] Judging Criteria must be able to be created by Chief Judge.
- [x] Judging Criteria must be able to be edited by GovHack Management Team.
- [x] Judging Criteria must be able to be edited by Competition Director.
- [ ] Judging Criteria must be able to be edited by Chief Judge.
- [x] There must be multiple Judging Criteria.

## Judging

- [x] Authenticated accounts associated with a project must be able to judge all projects.
- [x] Judges of Challenges must be able to judge all projects that entered their Challenge.
- [ ] Projects must be able to be marked as eligible.
  - @Cruion - what should be the default.
- [x] Projects must be able to be judged on each of the Judging Criteria leaving a score of between 1 (lowest) to 10 (highest).
- [x] Projects must be given a final score which is the sum of all scores for an individual judge.
- [x] Authenticated accounts and Judges judging a project must be displayed separately.
- [x] Judging for different Challenges must be displayed separately.
- [ ] Judging of Authenticated accounts must be averaged across all Judging.
- [x] Judging of each Challenge must be averaged across all Judging by that Challenge’s Judges.
- [x] Projects must be ranked under each Challenge by their final score which is viewable by Judges.
- [x] Projects must be ranked under each Challenge by their final score which is viewable by accounts with edit permissions for the Challenge.

## Competition

- [x] The Competition must be able to be edited by GovHack Management Team.
- [x] The Competition must be able to be edited by the Competition Director.
- [x] The Competition must be able to have starting times.
- [x] The Competition must be able to have ending times.
- [x] The Competition must be able to have five checkpoint times.

- [x] Each checkpoint time must be associated with a projects challenge time slot.
- [ ] Once a checkpoint occurs (with timezone offset) in a region, Challenges in the time slot must be publicly viewable on the Project.
- [ ] Once a checkpoint occurs (with timezone offset) in a region, Projects that have entered a Challenge in that time slot must be publicly viewable on the Challenge.

- [ ] The Competition page must show popularity of Challenges.

## Extras

- [ ] Can you make it that GovHack Management Team can add challenges for projects after the checkpoint has expired

## Future Considerations
The following are OUT OF SCOPE however should be noted.
The same system should be usable in future years without clearing data or rehosting.
Sponsors in the future will be able to complete a sponsorship expression of interest using the system. This will create an account for them during the process.
Sponsors in the future will be able to complete securing their sponsorship using the system.
Sponsors must be able to be created by an Authenticated User using a hidden URL.

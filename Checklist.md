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
- [x] Accounts must record bank details.
- [x] Accounts must not ask for bank details unless triggered by GovHack Management Team.
- [x] Accounts must be able to be set to ask for bank details by GovHack Management Team.
- [x] Accounts must record travel information.
   - [ ] Full legal name
   - [x] Departure Airport
   - [x] Flight Preference
   - [ ] Room Share Preferences
- [x] Accounts must not ask for travel information unless triggered by GovHack Management Team.
- [x] Accounts must be able to be set to ask for travel information by GovHack Management Team.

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
- [x] Projects must have a thumbnail image.
- [x] Projects must have a high resolution image.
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
- [x] DataSets must attempt to auto populate name and description from CKAN API.
  - [x] Pre Populate but should still be able to edit.
- [x] Projects must have a Region. Required.
   * Automatically filled based on team member make up. Where differences - give choice between.
- [x] Projects must have a Event Location. Required.
   * Automatically filled based on team member make up. Where differences - give choice between.
- [x] Projects must have up to five state/territory region challenges enter.
   * Ranked Checkboxes generated from region and national challenge lists.
- [x] Projects must have up to five national region challenges enter.
   * Ranked Checkboxes generated from region and national challenge lists.
- [x] Projects must only be able to add a challenge to a ranked slot if the associated checkpoint in The Competition has not occurred.
- [x] Projects must be able to remove a challenge after the associated checkpoint in The Competition has occurred.
- [x] For each challenge, projects must have a justification for why their entry meets the requirements of the challenge.
   * Not publically viewable.
- [x] Projects must have a source code URL.
- [x] Projects must have a video URL.
- [x] Projects must have a homepage URL
- [x] Projects must be able to be updated by any member of the team.
- [x] Projects must be able to be updated until the competition closes.
- [x] Projects must store all history of updates.
- [x] Projects must store all edit times.
- [x] Projects must store all accounts that edit the project.

## Extras

- [x] Changes Project section so url says teams rather than projects.

## Teams
Note regarding must in following: the system must allow it however unless required, the field is not mandatory for users to save the team.

- [x] Teams must have a name. Required.
- [x] Teams must have between 1 and 10 members. Required.
   - [x] The person creating the team is automatically part of the team.
   - [x] Not publically viewable.
- [x] Team members must be able to provisionally add new members by email address.
- [x] If no user is associated with the email address, the address will still
      be stored in case a user account is registered with this email address in the future.
- [x] Provisional team members must accept being part of the team before they  
      are added to the team and able to edit the project.
- [x] Team members must be able to remove themselves from a team.
- [x] Teams must be able to nominate one member of the team as Team Captain. Required.
- [x] Details of the team members are pulled from their user account.

### Extras

- [x] Same as challenges 'come back at x'
- [x] Have another look at team creation.
- [x] Remove team creation from event sign up
- [x] Make sure only challenges able to join are ones where team members an signed on.
- [x] a flag for participants to indicate if the team is a youth team. Boolean.
  Is your team a youth team (made up by at least 75% people aged under 18 years old)?
- [x] Team needs to have own urls.
- [x] Teams Public CSV add [TeamDataSet - URLs, Challenge Names],
    - [x] Team Member Count, URL for Project Page.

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
- [x] Challenges must be able to be approved for publication by GovHack Management Team.
- [x] Challenges must be able to be approved for publication by the Competition Director.
- [x] Challenges must have a name.
- [x] Challenges must have a Region.
- [x] Challenges must have a short description.
- [x] Challenges must have a long description.
- [x] Challenges must have a image.
- [x] Challenges must have a video URL.
- [x] Challenges must have dataset field URLs.
- [x] Challenges must have an eligibility criteria description.
- [x] Challenges must have a Sponsor(s).
- [x] Challenges must be able to be assigned Judges.

### Extras

- [x] Team can only enter challenges in their regions.
- [x] Teams can only link to an  event in their regions where they have at
    least one member.
- [x] Need extra picture for pdf
- [x] need extra asset for pdf.
- [x] show challenge page always but have 'come back at x'.
- [x] a challenge can be entered at any checkpoint a team can only enter the
    same challenge once
- [x] Challenges index - National Challenges at top, Regional by Alphabetical
    order after that.
- [x] Challenge Page - Should have all the data sets that it has linked.
- [x] Entries need to be on challenge page as well.
- [x] take checkpoint out of team entry on public team page display, remove
    checkpoint and region/national headings.
- [x] Admin Region page should show brief summary of challenge judgements
    before going into. Challenge No Judgements over number of judges.

## Sponsors

- [x] Sponsors must be able to be created by GovHack Management Team.
- [x] Sponsors must be able to be created by Region Directors.
- [x] Sponsors must be able to be created by Sponsorship Director.
- [x] Sponsors must be able to be edited by GovHack Management Team.
- [x] Sponsors must be able to be edited by Region Directors.
- [x] Sponsors must be able to be edited by Sponsorship Director.
- [x] Sponsors must be able to be edited by Sponsor Contacts.
- [x] Sponsors must be able to be approved for publication by GovHack Management Team.
- [x] Sponsors must be able to be approved for publication by Sponsorship Director.
- [x] Sponsors must have a name.
- [x] Sponsors must have a logo.
- [x] Sponsors must be able to be assigned Sponsor Contacts.
- [x] Sponsors must have a description.
- [x] Sponsors must have a URL.

### Extras
- [x] Images need to go to sponsor page when clicked on.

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
- [x] DataSets must attempt to auto populate name and description from CKAN API.
  - [x] Pre Populate but should still be able to edit.

  https://data.gov.au/dataset/slq-consultancies
  https://data.gov.au/api/3/action/package_show?id=slq-consultancies
  data.result.title = name
  data.result.notes = description

- [x] CSV for Public Datasets, project_name of teams that used data set.

### Extras

- [x] On Show Page match URL's and display projects that have utilised the dataset.
- [x] DataSets index should be sorted by region and then by alphabet.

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
- [x] Accounts with edit permissions must be able to contact registered attending accounts.
- [x] Accounts with edit permissions must be able to add attendees without accounts.
- [x] Accounts must not be able to registered to attend if the attendees is at capacity. Instead they will be waitlisted.

### Extras

- [x] A count on the events page that shows total registration for all Competition events.
- [x] Way to un publish events.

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
- [x] Accounts with edit permissions must be able to contact registered attending accounts.
- [x] Accounts with edit permissions must be able to invite accounts.
- [x] Accounts with edit permissions must be able to add attendees without accounts.

- [x] Accounts must not be able to be registered to attend if the attendees is at capacity. Instead they will be waitlisted.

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
- [x] National Events must have flight options to.
- [x] National Events must have flight options from.

- [x] Accounts with edit permissions must be able to view registered attending accounts.
- [x] Accounts with edit permissions must be able to contact registered attending accounts.
- [x] Accounts with edit permissions must be able to invite accounts.
- [x] Accounts with edit permissions must be able to add attendees without accounts.

- [x] Accounts must not be able to registered to attend if the attendees is at capacity. Instead they will be waitlisted.

## Judging Criteria

- [x] Judging Criteria must be able to be created by GovHack Management Team.
- [x] Judging Criteria must be able to be created by Competition Director.
- [x] Judging Criteria must be able to be created by Chief Judge.
- [x] Judging Criteria must be able to be edited by GovHack Management Team.
- [x] Judging Criteria must be able to be edited by Competition Director.
- [x] Judging Criteria must be able to be edited by Chief Judge.
- [x] There must be multiple Judging Criteria.

## Judging

- [x] Authenticated accounts associated with a project must be able to judge all projects.
- [x] Judges of Challenges must be able to judge all projects that entered their Challenge.
- [x] Projects must be able to be marked as eligible.
- [x] Projects must be able to be judged on each of the Judging Criteria leaving a score of between 1 (lowest) to 10 (highest).
- [x] Projects must be given a final score which is the sum of all scores for an individual judge.
- [x] Authenticated accounts and Judges judging a project must be displayed separately.
- [x] Judging for different Challenges must be displayed separately.
- [x] Judging of Authenticated accounts must be averaged across all Judging.
- [x] Judging of each Challenge must be averaged across all Judging by that Challenge’s Judges.
- [x] Projects must be ranked under each Challenge by their final score which is viewable by Judges.
- [x] Projects must be ranked under each Challenge by their final score which is viewable by accounts with edit permissions for the Challenge.

- [x] Peoples choice summary, broken up into tables by region where team is based.,
    no. of people who have judged, mean, mode, medium.
- [x] Popup in table that show all the individual peoples cards.

### Extras

- [x] eligibility based on have have data_story? video? and source_code_url
- [x] eligibility can change when updated.
- [x] Only team members with a published project and GovHack Volunteers.
- [x] Have a column on projects that shows what you voted and the score.
- [x] Just can't vote on your own projects.
- [x] a window popup on the public project for peoples choice and judges to vote.
- [x] make sure judges can mark teams eligibility.

## Competition

- [x] The Competition must be able to be edited by GovHack Management Team.
- [x] The Competition must be able to be edited by the Competition Director.
- [x] The Competition must be able to have starting times.
- [x] The Competition must be able to have ending times.
- [x] The Competition must be able to have five checkpoint times.

- [x] Each checkpoint time must be associated with a projects challenge time slot.
- [x] Once a checkpoint occurs (with timezone offset) in a region, Challenges
    in the time slot must be publicly viewable on the Project.
- [x] Once a checkpoint occurs (with timezone offset) in a region, Projects that have entered a Challenge in that time slot must be publicly viewable on the Challenge.
- [x] Make sure that someone can't sneakily enter themselves into a passed checkpoint.
- [x] Make sure that unpublishing teams will take them off the public screens.
- [x] After Competition end teams should not be able to access the team management area.
- [x] Reinspect Time.now to see if there is anything that could cause trouble.
- [x] People's choice and challenge judging are different periods.

### Extras

- [x] Can you make it that GovHack Management Team can add challenges for projects after the checkpoint has expired
- [x] Admin need to be able to revert back to a previous version of the project.
- [x] The Competition page must show popularity of Challenges.
- [x] on challenges page. - /challenge-dashboard static page. QLD |  NSW (alpha - sort)
  National Challenges (No. entries - sort) put is a json
- [x] Should record opening and closing times of people choice and challenge
  judgement to restrict access.
- [x] Should show teams based on name.
- [x] Should show based on where event is ???
- [x] challenge and projects should not show on the website till comp start.
  and when they do only the regions that are in the relevant time.
- [x] Find a way to stop the logger logging e-mails.
- [x] Fix the issue increasing capacity and moving people off the waitlist.

- [ ] Invitations to State Awards
  - [x] Options to view all teams that participated in the state's events and
    options to invite either the whole team or just the captain.
  - [x] Bespoke email construction must insert team name and participant
    display name.
  - [x] From a Default Mail but option to input a prefix identifier.
  - [x] preview of first e-mail in series.
  - [x] Preview of full list of people that the e-mail will go out to.
  - [x] Check that people are able to be e-mailed before sending invites.
  - [x] Person can be sent multiple invites but does not create additional
    registrations.
  - [x] Check box not to send to people if they are already attending.
  - [ ] e-mails render markdown / or send raw markdown for plaintext.
  - [x] Events Bulk Mails.
- [x] Entries should be identified as 'winners', 'runners up', and
      'honourable mentions' for challenges (no limit on any category).

- [ ] Add 'Would you like money' emails, requesting bank details, to go to
      team leader of the teams invited to the events.
  - [x] New Form - for entering bank details. BSB, ACC#, Acc Name, BankName/Branch.
  - [ ] Send e-mail to finance@govhack.org when complete listing
    - Competitor Name
    - team
    - any challenges that they have won.
    - bank details.
    - Link to view all this information on the hackerspace.
  - [x] region specific times as to when to request banking details. and to show
  that teams have won.

## Later

- [ ] Golden Tickets holders get flights paid for, and can be transferred to
another team member.

- [x] Option to send e-mails to people registered in the event.
- [x] Code of conduct needs to be agreed to by all existing and new users.
- [ ] For new users, this is a checkbox on the terms and conditions.
- [ ] For existing users banner message and inability to register for new events
  till code of conduct agreed to.
- [ ] implement static terms and conditions in the footer
- [x] Have option to include judges in peoples choice count on separate endpoint.
- [x] Ability for Govhack management team to add delete and update scorecards.

## Wednesday Morning

- Flight Registrations
  - Individuals New Assignment 'Golden Ticket' to the Competition.
  - Team 'Golden Ticket' Assignment can be team assignment. (can transfer)
  - Staff flights - Can be staff assignments.
- Enter in flights to to national awards.
  - flight code - description.
    - JS620 8 Nov 2018 - From Bris to Sydney with Jetstar
  - From and To.
- Bulk Email
  - Team
  - Individuals

### Still to do

- Optimise Registration Indexes.
- Constraint so that only one user per registration to an event.
- Make sure invitations do not appear before event is published.
- No duplicate correspondences or team/user orders.

## Future Considerations
The following are OUT OF SCOPE however should be noted.
The same system should be usable in future years without clearing data or rehosting.
Sponsors in the future will be able to complete a sponsorship expression of interest using the system. This will create an account for them during the process.
Sponsors in the future will be able to complete securing their sponsorship using the system.
Sponsors must be able to be created by an Authenticated User using a hidden URL.

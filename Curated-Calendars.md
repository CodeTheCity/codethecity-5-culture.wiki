###Note 
This is a carry over from a previous CTC - and it may have overlaps with other project ideas for CTC5. 

* Read the others - how could they be linked? 

## Situation

A lot of services are provided in the form of events, both one off and regular. ACC currently publishes [a detailed, rich calendar of events for the city](http://www.aberdeencity.gov.uk/xev_Event.asp). This involves a QA step to ensure quality and legitimacy of entries creating a high quality data set. It is published on the homepage of the council website and the content [made available as RSS](http://www.aberdeencity.gov.uk/accapps/rss/EventRSS.aspx).

## Opportunity

Allowing individuals to _easily_ re-pubish a portion of this calendar under a curated theme will make events more accessible / useful to more people.

## Benefits

- Greater access to events and services through better communication
- Richer use of council managed dataset
- Wider audience for dataset
- Potential to improve the core dataset

## Example Usage

Steven has two primary aged children that enjoy outdoor / nature activities. Steven curates a calendar to collect all the ranger walks, park events, beastie hunts etc... He creates a first version of his calendar in under 10 minutes.

Andy is a fan of 'off tv' comedians and curates a calendar of comedy shows in the city. He shares this on his comedy blog where he reviews shows, and uses it extensively to feed his twitter account.

## Possible Approach - Core Requirement

Create a tool which allows anyone (with any level of computer literacy) to create a filtered subset of the main calendar.

This could be achieved through a basic web app, and can be augmented with a mailing list to remind curators to update / send them events with certain categories / give suggestions.

These calendars should be shareable on blogs, twitter, synced to outlook/ google calendar etc... and be available though a friendly perm url / feed. 

## Extensions
Suggest some.

### Meta data

There is likely potential to improve the data about each event if multiple calendars are published.

### Adding events

If people subscribe to my list of nature events they might tell ME about an event that I haven't listed, rather than the council. This gives me opportunity to give data back to the core dataset. Create a tool to facilitate this - without bypassing QA and avoidance of dupes.

### Global layer

Ideally do this as a global or Europe level tool for sharing, with a 'city' level tool for master calendar management and a 'citizen' level tool for curating and publishing? Then if I want to publish a 'sci-fi signings' or 'maker fair' calendar I can poll all the calendars in London / UK / Europe for events without having to worry about individual councils different open data formats.
 
## Core Tasks / Team

- Coder - data layer for consuming existing calendar and creating subsets
- Coder / designer - work on the web app to create curated calendars
- Any - work on example curated lists for demo

## Tech Notes

Focus on URL structure from the start...

- events.codethecity.org/scotland/aberdeen
- events.codethecity.org/scotland/aberdeen/geekprimarykids
- events.codethecity.org/u/steve/ukmakerfairs
- events.codethecity.org/u/steve/ukopendata

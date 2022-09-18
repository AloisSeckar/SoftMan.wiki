### Status &#x1F7E1;

## Description
* local organizational unit 
* implements [IDatabaseEntity](wiki/interfaces::IDatabaseEntity)

## Attributes
* &#x1F7E2; `clubInfo` - basic info about the club (ID, name, logo, city, stadium, (year) registered, money)
* &#x1F7E2; `teams` - hashmap of teams participating in competitions (see [Team](wiki/core::Team))

## Methods
* &#x1F7E2; `getId` - get value of `clubInfo.clubId` (database table ID)
* &#x1F7E2; `persist` - save values into database
* &#x1F7E2; `getClubInfo` - lombok getter for `clubInfo` object
* &#x1F7E2; `getTeams` - get a list of all teams
* &#x1F7E2; `getTeamIds` - get a list of all team ids
* &#x1F7E2; `getTeamById` - get a team with given teamId or null, if no match
* &#x1F7E2; `isActive` - club has valid registration for current season
* &#x1F7E2; `formTeam` - create new team at given level 
    * limited to 3 teams (A,B,C) per level

## TODOs
* &#x1F534; Finish necessary logic for club handling
* &#x1F534; Allow setting up logo
* &#x1F534; Implement economy basics
* &#x1F534; Expand "stadium" from simple name to class with more attributes
### Status &#x1F535;

## Description
* local organizational unit 
* implements [IDatabaseEntity](wiki/interfaces::IDatabaseEntity)

## Attributes
* &#x1F7E2; `clubInfo` - basic info about the club (ID, name, logo, city, stadium, (year) registered, money)
* &#x1F7E2; `players` - hashmap of all registered players (see [Player](wiki/core::Player))
* &#x1F7E2; `teams` - hashmap of teams participating in competitions (see [Team](wiki/core::Team))

## Methods
* &#x1F7E2; `getId` - get value of clubId (database table ID)
* &#x1F7E2; `persist` - save values into database
* &#x1F7E2; `getClubInfo`
* &#x1F7E2; `getPlayers`
* &#x1F7E2; `getTeams`
* &#x1F535; `isActive` - club has valid registration for current season
* &#x1F535; `register` - register club for current season
* &#x1F535; `registerPlayer` - register given player for current season

## TODOs
* &#x1F534; Expand "stadium" from simple name to class with more attributes
### Status &#x1F7E1;

## Description
* local organizational unit 
* implements [IDatabaseEntity](wiki/interfaces::IDatabaseEntity)

## Attributes
* &#x1F7E2; `clubInfo` - basic info about the club (ID, name, city, stadium)
* &#x1F7E1; `players` - hashmap of all registered players // data type needs to change (see [Player](wiki/core::Player))
* &#x1F7E2; `teams` - hashmap of teams participating in competitions (see [Team](wiki/core::Team))

## Methods
* &#x1F7E2; `getId` - get value of clubId (database table ID)
* &#x1F7E2; `persist` - save values into database
* &#x1F7E2; `getClubInfo`
* &#x1F7E2; `getPlayers`
* &#x1F7E2; `getTeams`
* &#x1F535; `isActive` - club has valid registration for current season
* &#x1F535; `register` - register club for current season

## TODOs
* &#x1F534; Change playerList data type from "PlayerInfo" to "Player" (after introducing type)
* &#x1F534; Expand "stadium" from simple name to class with more attributes
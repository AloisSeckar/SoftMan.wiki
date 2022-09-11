### Status &#x1F7E1;

## Description
* representing one team in certain league
* implements [IDatabaseEntity](wiki/interfaces::IDatabaseEntity)

## Attributes
* &#x1F7E2; `teamInfo` - basic info about the team (ID, level, club (link), league (link))
* &#x1F7E2; `players` - list of players (see [Player](wiki/core::Player))
* &#x1F7E1; `battingOrder` - array list of players to start the game (meant to be re-designed)
* &#x1F7E1; `substitutes` - array list of substitues (meant to be re-designed)

## Methods
* &#x1F7E2; `getId` - get value of teamId (database table ID)
* &#x1F7E2; `persist` - save values into database
* &#x1F7E2; `getTeamInfo`
* &#x1F7E2; `getName` - proxy to `teamInfo.clubInfo.name`
* &#x1F7E2; `getLogo` - proxy to `teamInfo.clubInfo.logo`
* &#x1F535; `getCurrentLeague` - reference to League team is currently participating or null, if none (see [League](wiki/core::League))
* &#x1F7E2; `addPlayer` - add player into team (must meet gender and age criteria)
* &#x1F7E1; `getBatter` - meant to be redesigned...
* &#x1F7E1; `getFielder` - meant to be redesigned...
* &#x1F7E1; `fillPosition` - meant to be redesigned...
* &#x1F7E1; `addSubtitute` - meant to be redesigned...
* &#x1F7E1; `randomizeLineup` - meant to be redesigned...
* &#x1F7E1; `setLineup` - meant to be redesigned...

## TODOs
* &#x1F534; Redesign representation of batting order & substitutes + associated functions
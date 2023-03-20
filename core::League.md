### Status &#x1F7E2;

## Description
* encapsulating participating teams and their matches for one season
* implements [IDatabaseEntity](wiki/interfaces::IDatabaseEntity)

## Attributes
* &#x1F7E2; `leagueInfo` - basic info about the league (ID, leagueAboveId, leagueBelowId, leagueName, level, year, initial match ID)
* &#x1F7E2; `teams` - array of teams participating in the league (see [Team](wiki/core::Team))
* &#x1F7E2; `matches` - hashmap of all scheduled matches (see [Match](wiki/core::Match))
* &#x1F7E2; `standings` - array of current team standings in the league

## Methods
* &#x1F7E2; `getId` - get value of leagueId (database table ID)
* &#x1F7E2; `getLeagueInfo` (lombok getter)
* &#x1F7E2; `persist` - save values into database
* &#x1F7E2; `getName` - proxy to `leagueInfo.leagueName` + `leagueInfo.leagueYear`
* &#x1F7E2; `registerTeam` - register team into league
* &#x1F7E2; `scheduleMatches` - schedule all matches between registered teams
* &#x1F7E2; `getMatchesForDay` - get all matches scheduled for given day
* &#x1F7E2; `getMatchesForRound` - get all matches scheduled for given round
* &#x1F535; `saveMatch` - save given match into DB and include it into league standings
* &#x1F7E2; `getAdvancingTeams` - return ID of currently 1st and 2nd team in league standings
* &#x1F7E2; `getRelegatedTeams` - return ID of two currently last teams in league standings

## TODOs
* &#x1F534; Only allow registering teams before league become active
* &#x1F534; Only allow scheduling matches once
* &#x1F534; Alter weird logic of "saveMatch" currently being injected from outside
* &#x1F534; Be able to fetch matches dynamically from database
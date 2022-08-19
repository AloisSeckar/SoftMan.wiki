### Status &#x1F535;

## Description
* encapsulating participating teams and their matches for one season
* implements [IDatabaseEntity](wiki/interfaces::IDatabaseEntity)

## Attributes
* &#x1F7E2; `leagueInfo` - basic info about the league (ID, name, level, year, initial match ID)
* &#x1F7E2; `teams` - array of teams participating in the league (see [Team](wiki/core::Team))
* &#x1F7E2; `matches` - hashmap of all scheduled matches (see [Player](wiki/core::Match))
* &#x1F7E2; `matchesInRounds` - hashmap of scheduled matches organized into rounds (see [Player](wiki/core::Match))
* &#x1F7E2; `standings` - array of current team standings in the league

## Methods
* &#x1F7E2; `getId` - get value of leagueId (database table ID)
* &#x1F7E2; `getLeagueInfo` (lombok getter)
* &#x1F535; `persist` - save values into database
* &#x1F535; `registerTeam` - register team into league
* &#x1F535; `scheduleMatches` - schedule all matches between registered teams
* &#x1F535; `getTodayMatches` - get all matches scheduled for given day
* &#x1F535; `getRoundMatches` - get all matches scheduled for given round
* &#x1F535; `saveMatch` - save given match into DB and include it into league standings

## TODOs
* &#x1F534; Only allow registering teams before league become active
* &#x1F534; Only allow scheduling matches once
* &#x1F534; Alter weird logic of "saveMatch" currently being injected from outside
* &#x1F534; Be able to fetch matches dynamically from database
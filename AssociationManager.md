### Status &#x1F535;

## Description
* top level entity embracing all the softball "world" inside the game.
* implemented as singleton to be referenced throughout the whole app

## Attributes
* &#x1F7E2; `clock` - manager for working with dates (see [ClockManager](../wiki/managers::ClockManager))
* &#x1F7E2; `user` - manager for working with human player [1] (see [UserManager](../wiki/managers::UserManager))
* &#x1F7E2; `managedLeagues` - hash map of leagues managed throughout the association history (see [League](../wiki/core::League))
* &#x1F7E2; `registeredClubs` - hash map of all clubs ever registed in association  (see [Club](../wiki/core::Club))
* &#x1F7E2; `registeredPlayers` - hash map of all players ever registered in associationr (see [Player](../wiki/core::Player))
* &#x1F7E2; `currentTeams` - hash map of all teams participating in leagues for current year (see [Team](../wiki/core::Team))
* &#x1F7E2; `currentMatches` - hash map of all matches to be played in association for current year (see [Match](../wiki/core::Match))

## Methods
* &#x1F7E2; `reset` - resets all data to default (used mainly for unit tests)
* &#x1F7E2; `getLeagues` - get list of leagues for given year
* &#x1F7E2; `createNewLeague` - register new league into current year
* &#x1F7E2; `registerTeamIntoLeague` - register given team into given league
* &#x1F7E2; `getClubs` - get list of clubs (active only or all)
* &#x1F7E2; `getClubById` - find club by ID
* &#x1F7E2; `registerClub` - register new club or renew club registration for current season
* &#x1F7E2; `getTeamById` - find team by ID
* &#x1F7E2; `getPlayers` - get list of player (active only or all)
* &#x1F7E2; `getPlayerById` - find player by ID
* &#x1F7E2; `registerPlayer` - register new player or renew player registration for current season
* &#x1F7E2; `addCurrentTeam` - puts given team into `currentTeams` with void result
* &#x1F7E2; `getTeamById` - find team by ID (providing it exists in current season)
* &#x1F7E2; `addCurrentMatch` - puts given team into `currentMatches` with void result 
* &#x1F7E2; `getMatchById` - find match by ID (providing it exists in current season)
* &#x1F535; `getDailyMatches` - hashmap of all matches scheduled for current view date in respective leagues
* &#x1F535; `getDailyMatchesForUser` - list of all matches scheduled for current view date for player-controlled teams
* &#x1F535; `getDailyMatchesForLeague` - list of all matches scheduled for current view date for given league
* &#x1F535; `getRoundMatchesForLeague` - list of all games scheduled in given legue for given round
* &#x1F535; `isTodayMatch` - check if given match is to be played "today"
* &#x1F535; `nextDay` - auto-sim all unfinished matches and advances the world one day ahead
* &#x1F535; `simulateUntil` - auto-sim all matches and advances the world to the given date

[1] "human player" is adressed as "user" in order not be confused with "player" object instances

## TODOs
* &#x1F534; Allow filtering of club and player list
* &#x1F534; Extract logical subdomains into separate "managers" (for clubs, players, etc.)
* &#x1F534; Club registration should cost money
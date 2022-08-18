### Status &#x1F7E1;

## Description
* top level entity embracing all the softball "world" inside the game.
* implemented as singleton to be referenced throughout the whole app

## Attributes
* &#x1F7E2; `clock` - manager for working with dates (see [ClockManager](wiki/interfaces::ClockManager))
* &#x1F7E2; `managedLeagues` - hash map of leagues managed throughout the association history (see [League](wiki/core::League))
* &#x1F7E2; `registeredClubs` - hash map of all clubs ever registed in association  (see [Club](wiki/core::Club))
* &#x1F7E2; `registeredPlayers` - hash map of all players ever registered in associationr (see [Player](wiki/core::Player))
* &#x1F7E2; `playerClub` - shortcut to club controlled by human player
* &#x1F7E2; `playerLeague` - shortcut to league being played by player's team
* &#x1F7E2; `playerTeam` - shortcut to team controlled by player

## Methods
* &#x1F535; `getLeagues` - get list of leagues for given year
* &#x1F535; `createNewLeague` - register new league into current year
* &#x1F535; `getClubs` - get list of clubs (active only or all)
* &#x1F535; `getClubById` - find club by ID
* &#x1F7E1; `registerClub` - register new club or renew club registration for current season
* &#x1F535; `getPlayers` - get list of player (active only or all)
* &#x1F535; `getPlayerById` - find player by ID
* &#x1F7E1; `registerPlayer` - register new player or renew player registration for current season
* &#x1F534; Register team into league (league ID, team ID)
* &#x1F535; `getTodayMatchesForPlayer` - hashmap of matches playable by player in respective leagues
* &#x1F535; `getTodayMatches` - hashmap of all today games in respective leagues
* &#x1F535; `getRoundMatches` - list of all games in given legue and round
* &#x1F535; `nextDay` - auto-sim all unfinished matches (if confirmed) and advances the world one day ahead
* &#x1F535; `isTodayMatch` - check if given match is to be played "today"

## TODOs
* &#x1F534; Allow filtering of club and player list
* &#x1F534; Extract logical subdomains into separate "managers" (for clubs, players, etc.)
* &#x1F534; Remove "playerLeague" and "playerTeam" because the concept doesn't make sense in multi-league system
* &#x1F534; Club registration should cost money
### Status &#x1F7E1;

## Description
* top level entity embracing all the softball "world" inside the game.
* implemented as singleton to be referenced throughout the whole app

## Attributes
* &#x1F7E2; `year` - season, that is currently being played (initially Constants.START_YEAR)
* &#x1F7E2; `currentDate` - in-game date
* &#x1F7E2; `viewDate` - GUI browser date (user may navigate both to past and future)
* &#x1F7E2; `managedLeagues` - hash map of leagues managed throughout the association history
* &#x1F7E2; `registeredClubs` - hash map of all clubs ever registed in association
* &#x1F7E2; `registeredPlayers` - hash map of all players ever registered in association
* &#x1F534; `playerClub` - shortcut to club controlled by human player
* &#x1F7E2; `playerLeague` - shortcut to league being played by player's team
* &#x1F7E2; `playerTeam` - shortcut to team controlled by player

## Methods
* &#x1F535; `getLeagues` - get list of leagues for given year
* &#x1F7E1; `createNewLeague` - register new league into current year
* &#x1F535; `getClubs` - get list of clubs (active only or all)
* &#x1F535; `getClubById` - find club by ID
* &#x1F7E1; `registerClub` - register new club // full impl waiting for "active" flags
* &#x1F535; `getPlayers` - get list of player (active only or all)
* &#x1F535; `getPlayerById` - find player by ID
* &#x1F7E1; `registerPlayer` - register new player // full impl waiting for "active" flags
* &#x1F7E1; `nextSeason` - expire all active registrations + advance to next year // full impl waiting for "active" flags
* &#x1F534; Register team into league (league ID, team ID)
* &#x1F535; `prevViewDay` - set viewind date to -1 day
* &#x1F535; `nextViewDay` - set viewind date to +1 day
* &#x1F535; `adjustViewDay` - set viewing date to desired value
* &#x1F535; `nextDay` - auto-sim all unfinished matches (if confirmed) and advances the world one day ahead
* &#x1F7E1; `getTodayMatchForPlayer` - list of matches playable by player // only implemented for player's league
* &#x1F7E1; `getTodayMatches` - list of all today games // only implemented for player's league
* &#x1F7E1; `getRoundMatches` - list of all games in given round // only implemented for player's league
* &#x1F7E1; `isDayFinished` - check if all games for today are finished // only implemented for player's league
* &#x1F535; `isTodayMatch` - check if given match is to be played "today"

## TODOs
* &#x1F534; Allow filtering of club and player list
* &#x1F534; Extract logical subdomains into separate "managers" (e.g. for clubs or date handling)
* &#x1F534; Remove "playerLeague" and "playerTeam" because the concept doesn't make sense in multi-league system
* &#x1F534; Adjust methods to support multi-league system
* &#x1F534; Move getTodayMatches and getRoundMatches to League-level
* &#x1F534; Club registration should cost money
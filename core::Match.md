### Status &#x1F7E1;

## Description
* representing one match between two teams

## Attributes
* &#x1F7E2; `matchInfo` - basic info about the match (ID, number, match day, stadium, league ID, league round, home team ID, away team ID, status)
* &#x1F7E2; `awayLineup` - information about away team lineup (see [Lineup](wiki/core::Lineup))
* &#x1F7E2; `homeLineup` - information about away team lineup (see [Lineup](wiki/core::Lineup))
* &#x1F7E2; `boxScore` - information about overall result + points for each team inning by inning (see [Lineup](wiki/core::stats::BoxScore))
* &#x1F7E2; `playByPlay` - a list of all plays that happened during the match

## Methods
* &#x1F7E2; `getId` - get value of matchID (database table ID)
* &#x1F7E2; `printPlayByPlay`
* &#x1F7E2; `isScheduled`
* &#x1F7E2; `isActive`
* &#x1F7E2; `isFinished`
* &#x1F535; `belongsToLeagueAndDate`
* &#x1F535; `belongsToLeagueAndRound`
* &#x1F535; `getMatchDetail` - either get match by given `matchId` from AssociationManager inner memory (see [AssociationManager - getMatchById](wiki/AssociationManager)) or load all the information from DB

## TODOs
* &#x1F534; Load all necessary info from DB properly
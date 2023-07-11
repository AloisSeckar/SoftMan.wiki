### Status &#x1F7E1;

## Description
* the actual player 
* implements [IDatabaseEntity](wiki/interfaces::IDatabaseEntity)

## Attributes
* &#x1F7E2; Name
* &#x1F7E2; Gender
* &#x1F7E2; Birthdate
* &#x1F7E2; Number
* &#x1F7E2; Attributes
* &#x1F534; List of all registrations
* &#x1F534; List of all team assignments
* &#x1F534; List of all stats

## Methods
* &#x1F7E2; `getId` - get value of clubId (database table ID)
* &#x1F7E2; `persist` - save values into database
* &#x1F534; Get basic info
* &#x1F7E2; Get age from birthdate
* &#x1F7E2; Get attributes
* &#x1F535; `isActive` - player has valid registration for current season
* &#x1F535; `register` - register player for current season
* &#x1F7E2; `increaseFatigue` - based on given activity and player's endurance, it adds some amount of fatigue to player
* &#x1F7E2; `decreaseFatigue` - based on player's recovery, it removes some amount of fatigue to player (or set it to 0)
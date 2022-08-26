### Status &#x1F7E2; 

## Description
* class for handling date-related operations

## Attributes
* &#x1F7E2; `currentDate` - the current day inside the simulation
* &#x1F7E2; `viewDate` - the day that the player is currently viewing (past, present or future)

## Methods
* &#x1F7E2; `reset` - resets all data to default (used mainly for unit tests)
* &#x1F7E2; `prevViewDay` - set viewing date to -1 day
* &#x1F7E2; `nextViewDay` - set viewing date to +1 day
* &#x1F7E2; `adjustViewDay` - set viewing date to desired value
* &#x1F7E2; `plusDays` - add given amount of days to current date
* &#x1F7E2; `getYear` - extract the year from current date
* &#x1F7E2; `nextYear` - sets current date to 1.1. of next year
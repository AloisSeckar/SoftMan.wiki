### Status &#x1F535;

## Descrption
* manager for helper database containing source data for random game world generation
* currently only player names are stored in here, but this may change in the future
* only plain JDBC is used for connecting into underlying [SQLite](https://www.sqlite.org/index.html) database
* singleton implementation

## Methods
* `getRandomFirstName` - returns random String from `softman_firstnames` source table for given gender ('M' or 'F')
* `getRandomLastName` - returns random String from `softman_lastnames` source table for given gender ('M' or 'F')
* `closeConnection` - correctly perform close operation on the connection (the connection is auto-initiated and not available from outside)

## TODO
* Unit tests
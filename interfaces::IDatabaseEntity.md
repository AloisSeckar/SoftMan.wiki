### Status &#x1F7E2;

## Descrption
* interface for common DB-related operations
* implementation indicates target logical class contains data that are being persisted into DB
* such class always contains at least one "XyzInfo" attribute - an object that holds the actual DB data

## Interface methods
* `getId` - adapter to access database object ID (generated long)
* `persist` - wrapper around DB-saving operations
### Status &#x1F535;

## Descrption
* manager responsible for DB operations
* works with underlaying [SQLite DB](https://www.sqlite.org/index.html) using [OrmLite](https://ormlite.com/) service classes
* singleton implementation

## Attributes
* `daoList` - list of [DaoManager](./db::DaoManager) instances that provide CRU operations for respective ORM classes
* `conn` - [OrmLite](https://ormlite.com/) object providing connection into DB

## Methods
* `setConnection` - initiate the `conn` object and all managers from `daoList`
* `saveObject` - find suitable manager from `daoList` based on given `objectClass` and try to perform `persist` operation on given `object`
* `getObjectById` - find suitable manager from `daoList` based on given `objectClass` and try to retrieve DB object by given `objectId`
* `getObjectsByQuery` - find suitable manager from `daoList` based on given `objectClass` and try to retrieve a list of DB objects filtered by given `column` containing given `value `
* `closeConnection` - correctly perform close operation on the `conn` object

## TODO
* Unit tests
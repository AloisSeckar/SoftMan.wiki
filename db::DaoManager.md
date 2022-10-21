### Status &#x1F535;

## Descrption
* class for handling common DB-related operations
* generics are being used to aviod code repetition
* [GameDBManager](./db::GameDBManager) contains one instance for every managed ORM class


## Attributes
* `dao` - [OrmLite](https://ormlite.com/) `com.j256.ormlite.dao.Dao` interface bound to respective ORM class
* `typeParameterClass` - name of the class supported in current instance (must extend [AbstractDBEntity](./db::AbstractDBEntity))

## Methods
* `getTypePameterClass` - lombok getter for `typeParameterClass`
* `init` - prepare the actual database table iside given DB `conn` using [OrmLite](https://ormlite.com/) service classes. If `dropExisting == true`, existing DB table will be dropped and rewritten.
* `saveObject` - create (if `getId == 0`) or update (if `getId > 0`) DB record from given `object` of `getTypePameterClass`
* `getObjectById` - get the DB record for given `objectId`. The result will be of `getTypePameterClass` or `NULL` if no matching record found.
* `getObjectsByQuery` - get the list of DB records filtered by given `column` containing given `value `. The result will be a list of 0-n matching `getTypePameterClass` records.

## TODO
* Unit tests
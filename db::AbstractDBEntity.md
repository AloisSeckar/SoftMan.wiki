### Status &#x1F7E2;

## Descrption
* abstract class to identify ORM class
* all ORM classes extend this and provide their own implementation of `getId` and `persist` methods
* it is used to help bounding ORM object to its [DaoManager](./db::DaoManager) 

## Methods
* `getId` - get DB ID for the object (`long`)
* `persist` - perform the actual save into SQLite databse

#### Overrides
* `hashCode` - hash code for the result of `getId` call
* `equals` - true, if results of `getId` equal and child classes are the same
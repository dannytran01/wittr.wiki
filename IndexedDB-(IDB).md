# <a name="idb"></a>IndexDB

1. [Getting Started](#getting_started)
2. [Using Indexed DB Promise Library](#idb_p_library)
    1. [Create DB and Data Store](#create_db)
    1. [Read from DB](#read_db)
    1. [Write to DB](#write_db)
1. [Versioning in IDB](#versioning)
1. [Indexing in IDB](#indexing)
1. [Cursor for Data Retrival](#cursor)

## <a name="getting_started"></a>Getting Started
**What is it?** A web platform database. Similar to NoSQL

**Structure**
* Can have any number of db with unique names. Generally one DB per app
    * Has multiple object store: Like table? (Posts, preferences, users...)
    * Can store type: string, number, array, objects, date
* Key types
    * Out-of-line keys => key is 'Jane' and value is '41'
    * In-line keys => Are objects where the property value are key: {name: 'Jane', age: 41}
    * Must be unique per object store
* Method as part of transaction
    * Get -> Get first value from "people" store
    * Set -> Add "hello:world" to "keyval" store
    * Update -> Change person's name to "James"
    * Remove 
    * Iterate
* If one of the transaction fails, **NONE of them are applied**
* Has ability to index properties in a given store/table

## <a name="idb_p_library"></a>Using Indexed DB Promise Library
**What?** A library to simplify IDBRequest 
**Library Link:** https://github.com/jakearchibald/idb 
**Original API:** https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API

### <a name="create_db"></a>Create DB and Data Store
Starting - Create, update, remove object stores and indexes using the only allowable method:
```
import idb from 'idb';

//Open existing db, version, if existing db and version doesn't exist/match, upgradeDb (setup callback) is called
var dbPromise = idb.open('test-db', 1, upgradeDb => {
});
```

Create an object store and put a VALUE - KEY (WATCH OUT!)
```
var dbPromise = idb.open('test-db', 1, upgradeDb => {
   var keyValStore = upgradeDb.createObjectStore('keyval');
   keyValStore.put('myVal', 'myKey');
});
```
Now you have the ability to get and set items into that dbPromise var.

### <a name="read_db"></a>Read from DB
1. Need to create a transaction
2. pass objstore to use from the database AND transaction (transaction can have multiple object store)
3. Call .get for the key of interest to return a promise that will resolve to a value

```
dbPromise.then(db => {
   var tx = db.transaction('keyval');
   var keyValStore = tx.objectStore('keyval');
   return keyValStore.get('myKey');
}).then(val = >{
   console.log("The value for myKey is:" + val);
});
```

### <a name="write_db"></a>Write to DB
```
dbPromise.then(db => {
   var tx = db.transaction('keyval', 'readwrite');
   var keyValStore = tx.objectStore('keyval');
   keyValStore.put('myVal', 'myKey');
   return tx.complete; //a promise
}).then(() = >{
   console.log("Successfully added new value");
});
```

## <a name="versioning"></a>Versioning in IDB
When [creating](#create_db) a DB, you could set versions 1, 2, 3...etc. Version 0 is the start of the 'oldVersion'.  
With each database upgrade, one needs to version their db like this:
```
var dbPromise = idb.open('test-db', 2, upgradeDb => {
   switch(upgradeDb.oldVersion){
      //if 'keyval' was never made, make it now
      case 0:
         var keyValStore = upgradeDb.createObjectStore('keyval');
         keyValStore.put("world", "hello");
      case 1: 
         upgradeDb.createObjectStore('people', {keyPath: 'name'});
   }
});
```

## <a name="indexing"></a>Indexing in IDB
1. Need to set during idb.open()
2. Obtain the objectStore
3. Create index with a name, and then the index column name

```
      case 2:
         var peopleStore = upgradeDb.transaction.objectStore('people');
         peopleStore.createIndex('indexName', 'columnToBeIndexed');
```
Then you can get the results using:

```
     var animalIndex = peopleStore.index('indexName');
     return animalIndex.getAll('cat'); //like a WHERE columnToBeIndexed == 'cat'   
```

## <a name="cursor"></a>Cursor for Data Retrival
Just like how we use it in SQL
```
//get cursor from the object store
var peopleStore = tx.objectStore('people');
var ageIndex = peopleStore.index('age');

return ageIndex.openCursor();
}).then(cursor => {
   if(!cursor) return;
   console.log('Check the first cursor value: ' , cursor.value.name); //name is a prop of that object...
});

//neat trick to iterate
.then(logPerson(cursor) => {
   if(!cursor) return;
   console.log('Check the first cursor value: ' , cursor.value.name);
   return cursor.continue().then(logPerson); <------ recursive loop
});
```
Other common API:
* return cursor.advance(2) //skip first two items
* cursor.update(newValue)
* cursor.delete()


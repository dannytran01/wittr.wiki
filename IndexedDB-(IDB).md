1. [IndexDB](#idb)
    1. [Getting Started](#getting_started)
    2. [Using Indexed DB Promise Library](#idb_p_library)
        1. Create DB and Data Store
        1. Read from DB

# <a name="idb"></a>IndexDB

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


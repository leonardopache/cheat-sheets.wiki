[[Home]]

# mongodb

Collection export: `mongoexport` is part of the _MongoDB Database Tools_ package.

```sh
mongoexport --uri="mongodb://[user]:[pwd]@[mgdb-host]:27017/[db]"  --collection=[collection]  --out=[file-output].json
```

Collection import: `mongoimport` is part of the _MongoDB Database Tools_ package.

```sh
mongoimport --uri="mongodb://[user]:[pwd]@[mgdb-host]:27017/[db]"  --collection=[collection]  --file=[file].json
```

Super basic collections query
```
// Connection 
mongosh "uri"

// Show all dbs
show dbs

// Show all collection name from the db
db.getCollectionNames()

// Search
db.devices.find({})
db.mycollection.find({"property-to-filter":{$exists:true}});
// search by value in property List
db.mycollection.find({"prop-list": {$elemMatch: { $in: ["list-value"] }}})
db.mycollection.find({"prop-list": {$in: ["list-value"] }})


```
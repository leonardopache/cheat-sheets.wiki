[[Home]]

# MongoDB Cheatsheet

Quick commands for import/export, local replica set setup, and common shell queries. The examples keep the original commands and add context so they are easier to reuse.

Collection export: `mongoexport` is part of the _MongoDB Database Tools_ package.

```sh
mongoexport --uri="mongodb://[user]:[pwd]@[mgdb-host]:27017/[db]"  --collection=[collection]  --out=[file-output].json
```

Collection import: `mongoimport` is part of the _MongoDB Database Tools_ package.

```sh
mongoimport --uri="mongodb://[user]:[pwd]@[mgdb-host]:27017/[db]"  --collection=[collection]  --file=[file].json
```
Set the brew MongoDB as replicaSet (configuring homebrew.mxcl.mongodb-community@5.0.plist@)
```sh
# The configuration is basicaly add the configuration in the mongo.cig 
# Usually this is the path /opt/homebrew/etc/mongod.conf

replication:
  replSetName: rs0
# restart the service
brew services stop mongodb-community@5.0
brew services start mongodb-community@5.0

#To find the services names 
brew services

#Mac user Brew also has a .plist file that is a property list file used to manage services and daemons on macOS.
# insteado of change the mongo.config it's possible to add the replication param in this file 
    <string>/opt/homebrew/etc/mongod.conf</string>
	<string>--replSet</string>
	<string>rs0</string>
# Stop and restart the servie

# After the configuration I think is needed to initiate the replicaset 
mongosh 
rs.initiate({ _id: 'rs0', members: [ { _id: 0, host: 'localhost:27017' } ]})
rs.status()

```

This is useful when local development needs MongoDB transactions or change streams.

## Super basic collection queries
```sh
# Connection 
mongosh "uri"

# Show all dbs
show dbs

# Show all collection name from the db
db.getCollectionNames()

# Search
db.mycollection.find({})
db.mycollection.find({"property-to-filter":{$exists:true}});
db.mycollection.aggregate([{$sort:{"createAt":1}}])
# search by value in property List
db.mycollection.find({"prop-list": {$elemMatch: { $in: ["list-value"] }}})
db.mycollection.find({"prop-list": {$in: ["list-value"] }})

# find if list has elements
db.mycollection.find({prop-list: {$exists:true, $ne:[]}})

# flatten the list of documents into an array of some property
db.mycollection.aggregate([
	{$unwind: "$propertyList"}
])

# find in a composite id
db.mycollection.find({"_id.property-id": "value"})


# group values of brandId and create a list of unique countryId and a list of the collection item 
# commented if want to make some filtering before.
db.stores.aggregate([
    // {
    //     $match: { "_id.brandId": true }
    // },
    {
        $group: {
            _id: { $toUpper: "$_id.brandId" },
            countries: {$addToSet: "$_id.countryId" },
            stores: { $push: "$$ROOT" }  
        }
    }
])

# group by two id's (brandId and countryId) and cont the number of registry for each agrupation
db.stores.aggregate([ 
	{ 
		$group: { 
			_id: { $toUpper: "$_id.brandId" }, 
			countries: { $addToSet: "$_id.countryId" }, 
			stores: {$sum:1} 
		} 
	}
])

db.logs.aggregate([
	{
		$group:{
			_id: { $toUpper: "$status" },
			count: { $sum:1 }
		}
	},
	{$sort:{"createAt":1}}])

//Agregate based on a list but taking this list as a string, not grouping by each element of this list
db.stores.aggregate([
    {
        $group: {
            _id: "$departaments" ,
            count: { $sum: 1 }
        }
    }
])

//Grouping by each element of the list and counting the number of documents this elements has
db.stores.aggregate([
    { $unwind: "$departaments"},
    {
        $group: {
            _id: "$departaments",
            documentCount: {$addToSet: "$_id"}
        }
    },
    { $project: {"_id": 0, group: "$_id", count: {$size : "$documentCount"}}},
    { $sort: {count: -1}}
])

```sh 
# The aggregate examples below are more domain-specific, but they are still useful patterns for regex filtering, nested IDs, and counting documents.

db.logs.find({content: /.*some-text.*/i}).sort({time:-1})

```

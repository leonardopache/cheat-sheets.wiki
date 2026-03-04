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

Super basic collections query
```sh
# Connection 
mongosh "uri"

# Show all dbs
show dbs

# Show all collection name from the db
db.getCollectionNames()

# Finds "user", "User", "USER", etc. 
# locale: "en_US" ->  Specifies the language rules 
# strength: 2  -> Level 2 ignores case
db.users.find({ username: "user" }).collation({ locale: "en_US", strength: 2});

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
db.storeSnap.aggregate([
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
db.storeSnap.aggregate([ 
	{ 
		$group: { 
			_id: { $toUpper: "$_id.brandId" }, 
			countries: { $addToSet: "$_id.countryId" }, 
			stores: {$sum:1} 
		} 
	}
])

db.schedulerLogs.aggregate([
	{
		$group:{
			_id: { $toUpper: "$status" },
			count: { $sum:1 }
		}
	},
	{$sort:{"createAt":1}}])

//Agregate based on a list but taking this list as a string, not grouping by each element of this list
db.pools.aggregate([
    {
        $group: {
            _id: "$inventoryFilterTag.groups" ,
            count: { $sum: 1 }  
        }
    }
])

//Grouping by each element of the list and counting the number of documents this elements has
db.pools.aggregate([
    { $unwind: "$inventoryFilterTag.groups"},
    {
        $group: {
            _id: "$inventoryFilterTag.groups",
            documentCount: {$addToSet: "$_id"}
        }
    },
    { $project: {"_id": 0, group: "$_id", count: {$size : "$documentCount"}}},
    { $sort: {count: -1}}
])

```

```
db.webLogs.find({content: /.*susa-lbisz-p01a.sys.schwarz.*/i})
   .sort({time:-1})
db.devices.find({"_id": /.*susa-lbisz-p01a.sys.schwarz.*/i})

db.certificates.find({"_id.loadBalancer": /.*susa-lbisz-p01a.sys.schwarz.*/i})
db.dataGroups.find({"_id.loadBalancer": /.*susa-lbisz-p01a.sys.schwarz.*/i})
db.monitors.find({"_id.loadBalancer": /.*susa-lbisz-p01a.sys.schwarz.*/i})
db.policies.find({"_id.loadBalancer": /.*susa-lbisz-p01a.sys.schwarz.*/i})
db.pools.find({"_id.loadBalancer": /.*susa-lbisz-p01a.sys.schwarz.*/i})
db.rules.find({"_id.loadBalancer": /.*susa-lbisz-p01a.sys.schwarz.*/i})
db.vips.find({"_id.loadBalancer": /.*susa-lbdmz-p01a.sys.schwarz.*/i, "inventoryFilterTag.location":"COUNTRIES"})

db.devices.find(
    {
        locationType:{ $ne: "DC"},
        // _id: /.*sus.*.-.*.-p0.*.sys.schwarz.*/i
        countryCode: "us"    
    }
)

db.pools.find({"_id.name": /.*L-VIP-LDAP_pool.*/i})
   .projection({})
   .sort({_id:-1})
   .limit(100)


db.pools.find(
    { 
	    poolMonitor: {$exists: false},
        "_id.name": /.*po_dunkov_test.*/i
        // "": ""
    })
    //.projection(["monitor", "monitors", "poolMonitor"])
db.pools.find(
    { 
        "inventoryFilterTag.location": "AUSTRIA"
        ,"poolMonitors": {$ne: "null"}
    })
    //.projection(["monitor", "monitors"])

```
AAA
```
db.policies.find({"default": {$regex: /true/}})

db.policies.find({"hitCounts": {"$regex": '0'}})

    
// db.policies.aggregate([
//         {"$match": {"$and": [{"default": {"$eq": true}}]}}, 
//         {"$group": {_id: "$_id" }}
//     ])
    
    
```

``` js
/*count registry to delete */
db.vips.find(
{
	"lastModifiedDate":{$exists:false}, 
	"_id.loadBalancer": "sdea-lbasp-p101.sys.schwarz"
})
.count()


```

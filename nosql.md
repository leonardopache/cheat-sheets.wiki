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
```sh
# Connection 
mongosh "uri"

# Show all dbs
show dbs

# Show all collection name from the db
db.getCollectionNames()

# Search
db.devices.find({})
db.mycollection.find({"property-to-filter":{$exists:true}});
# search by value in property List
db.mycollection.find({"prop-list": {$elemMatch: { $in: ["list-value"] }}})
db.mycollection.find({"prop-list": {$in: ["list-value"] }})

# find in a composite id
db.storeSnapImported.find({"_id.brandId": "L"})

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


```
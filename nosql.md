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


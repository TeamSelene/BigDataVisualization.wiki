# The `point` Collection

The `point` collection is a refactored version of `spot_data` from the original database. The fields are: **`ref1`**, **`ref2`**, **`meta`**, **`file`**, **`qa`**, **`raw`**, **`loc`**

### Geospatial Queries
Point data uses MongoDB's [2dsphere](https://docs.mongodb.com/v3.2/core/2dsphere/) index enabling [geospatial queries](https://docs.mongodb.com/v3.2/reference/operator/query-geospatial/) which are stored in `loc`. Each collection consists of documents which represents one point. **Coordinates are stored in [longitude, latitude]**

~~~~shell
> db.points.findOne()['loc']
{ "type" : "Point", "coordinates" : [ 160.611921773, -70.7620361511 ] }
~~~~

`loc` allows us to ask questions like: "How many points are located within a circle at point `[160, -73]` with radius `5`"

~~~~shell
> db.points.find({    loc: {       $geoWithin: { $center: [[160, -73], 5] }    } }).count()
3585
~~~~

### Getting values

`spot_data` stored values (reflectance, raw, etc.) in a dict-like `{reflectance : value}` structure. The keys are exactly the same for every single field in every single point. Therefore, they were removed from the database and are now being stored in a list. As MongoDB stores everything exactly as they are placed in the document, this can save a large amount to space since we don't need duplicate keys in every document. Instead, we can map an index to a wavelength (index `0` is always `516.6`, `1` is `518.4`, `2` is `524.7`, etc.). The new data structure is more like a parallel array of wavelengths and values. Wavelengths can be stored in one place and the values are stored in the database as **`ref1`**, **`ref2`**, **`qa`**, **`raw`**.

~~~~python
>>> point = client.selene.points.find_one()

>>> print(point['ref1'])
[0.0295, 0.0357, 0.0367, 0.038, 0.0385, 0.0402, 0.0409 ...

>>> print(point['raw'])
[3739.0, 3805.0, 3860.0, 3891.0, 3958.0, 3975.0, 3976.0 ...

>>> print(wavelengths) # stored in memory somewhere in the program
[512.6, 518.4, 524.7, 530.4, 536.5, 542.8, 548.7, 554.5 ...
~~~~

Everything that was in `ancillarydata` is now in `meta` and has been left unchanged for now.
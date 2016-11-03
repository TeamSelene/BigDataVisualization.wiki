# The Collections

The original MongoDB database has two collections: spot_data & image_data 

~~~~
> show collections
image_data
spot_data
~~~~

## Spot Data

`spot_data` has the reflectance values we are looking for.  

The document has the fields:
* **REF1** - Reflectance 1
* **REF2** - Reflectance 2
* **RAW** - The raw DN values
* **NSPECTRA** - Not 100% sure, but seems to be the number of points to a file
* **FILE** - Image file associated to the spot_data document
* **QA** - Seems to be a quality measurement 
* **ANCILLARYDATA** - Contains miscellaneous core data, including spot locations 
* **OBSERVATION_ID** - Who knows!

> **Note on REF1 & REF2** The two arrays for reflectance have different photometric correction applied. One is for mare (dark stuff) and the other for highlands (light stuff).

Sometimes you see `RAD` for radiance, but we have no need for it.  
The two keys of interest are `REF1` & `REF2`, short for reflectance one and two.

```
> db.spot_data.findOne()["REF1"]
{"512.6":0.0295,"518.4":0.0357,"524.7":0.0367,"530.4":0.038 ... }
> db.spot_data.findOne()["REF2"]
{"512.6":0.0286,"518.4":0.0347,"524.7":0.0355,"530.4":0.0368 ... }
```

The two records are written as key value pairs starting. The keys are wavelengths in nanometers and the value is the reflectance of the surface at that particular wavelength measured in the watt per steradian per square metre. 

The key `ancillarydata` contains important metadata, this will tell use where the point exists on the planet in longitude and latitude along with giving us incidence, emission, and phase angles.  

## Image Data

Image data contains the metadata for a whole image. The `file` key contains a file name from where the original image was generated from. These keys can be matched in order to find the right document (MongoDBnese for a record) that matches with the spot data. 

The collection has many fields, but the ones of interests are:

* SP_SPECTRUM_REF1 - contains storage and format data for REF1
* SP_SPECTRUM_REF2 - contains storage and format data for REF2
* SP_SPECTRUM_RAW -  contains storage and format data for RAW
* FILE - File pointer for source file
* ANCILLARY_AND_SUPPLEMENT_DATA - contains storage and format data for the image


**Example output**
```
> db.spot_data.findOne()['file']
/work/projects/jaxa02/SP_Level2C/02/2008/08/08/SP_2C_02_03709_S713_E1607.sl2
> db.image_data.findOne({"file":"/work/projects/jaxa02/SP_Level2C/02/2008/08/08/SP_2C_02_03709_S713_E1607.sl2"})['SP_SPECTRUM_REF1']
{
	"SAMPLE_BITS" : 16,
	"OFFSET" : 0,
	"IMAGE_VALUE_TYPE" : "REFLECTANCE",
	"SCALING_FACTOR" : 0.0001,
	"LINE_SAMPLES" : 296,
	"SAMPLE_TYPE" : "MSB_UNSIGNED_INTEGER",
	"LINES" : 76,
	"UNIT" : "ND"
}
```




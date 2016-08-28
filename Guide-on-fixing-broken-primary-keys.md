###Find a dataset with an error
* Go to the `places_sync_tasks` table
* Sort by `error_messages` Ascending
* Find the next error in the list
	* The error messages will start with `SQLITE_CONSTRAINT: UNIQUE`
* To make it easy, this is the list
	* 1446
	* 1606
	* 1914
	* 1489
	* 1501
	* 1609
	* 1520
	* 1811
	* 2008
	* 1612
	* 1759
	* 1500
	* 1425
	* 1660
	* 1771
	* 1722
	* 1783
###Look up the dataset in the sources table
* Go to the `places_sync_tasks` table
* Type into the SQL box `SELECT "connection", "field_primary_key" FROM nps.places_sync_sources WHERE "cartodb_id" = {source_id};`
	* replace `source_id` with the id from the last step
* look in the connection field for the URL to ArcGIS Online and the Layer
```
{
 "type":"arcgis",
 "url":"http://services1.arcgis.com/fBc8EJBxQRMcHlei/ArcGIS/rest/services/FLFO/FeatureServer/",
 "layer_name":"Trail",
 "layer_id":12}
```

* In to above example the values are `http://services1.arcgis.com/fBc8EJBxQRMcHlei/ArcGIS/rest/services/FLFO/FeatureServer/` and `12`
* Navigate your browser to that endpoint  
	* ex ``http://services1.arcgis.com/fBc8EJBxQRMcHlei/ArcGIS/rest/services/FLFO/FeatureServer/12`
	* Run a Query on the dataset in ArcGIS Online with the following query fields
	* `Where:	1=1`
	* `Out Fields:	*`
	* `Return Geometry:	False`
* Look for the field that was noted as the `field_primary_key` in the source, and make sure that it is not actually unique.
* Look through the fields available and determine if there is another field that can be used as the Primary Key.
	* In **worst case** the OBJECTID can be used
* One a new primary key is identified, run the following query on the `places_sync_sources` table 
	* `UPDATE nps.places_sync_sources SET "field_primary_key" = "{new primary key}" WHERE "cartodb_id" = {source_id};`
	* **BE CAREFUL** with this query, since it can over write the places_sync table (although it *is* backed up, so don't worry too much)
### REPEAT
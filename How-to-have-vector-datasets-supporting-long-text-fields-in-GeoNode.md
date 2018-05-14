When uploading a shapefile to GeoNode, text fields length in PostGIS will be the same length as it is in the shapefile, which can't exceed 255 characters.
How is it possible to have vector datasets supporting long text fields in GeoNode?
There is a number of different workflows.

# Create layers from the "Create Layer"

All of the string fields created using this tool will have text which can contain any number of characters

# Alter fields after uploading a shapefile

When uploading a shapefile, text fields length in PostGIS will be the same length as it is in the shapefile, which can't exceed 255 characters.
It is possible, by the GeoNode administrator, make any text fields of the uploaded shapefile to support a larger number of character.
Let's suppose a shapefile named "shape_desc" has been uploaded to GeoNode: here is how a GeoNode administrator can alter a field of the shapefile ("descriptio") to support an infinite number of characters in PostgreSQL/PostGIS:

  ALTER TABLE shape_desc
    ALTER COLUMN descriptio TYPE character varying;

After this action users will be able to add any text in the "descriptio" field of the vector layer.

# Import an existing layer in PostgreSQL/PostGIS and register it for GeoNode with the updatelayers command

There are a number of formats that can be used in order to store text fields which contains more than the 255 characters that shapefile can.

For example using QGIS it is possible to create a layer using the spatialite format, which supports text field with unlimited text field length. Then it is possilbe to import the layer to the GeoNode PostGIS/PostgreSQL database and register it in GeoNode using the updatelayers command.

Here is a full sample:

0) create a spatialite database in QGIS. Name the database "camp_test"
1) create a layer in spatialite format using QGIS. Name the layer "layer_test"
2) use QGIS to edit the layer and its text fields
3) import the spatialite layer in the PostgreSQL/PostGIS GeoNode database using ogr2ogr (or QGIS itself). If using ogr2ogr:

    ogr2ogr -f PostgreSQL PG:"dbname='wmdata' host='localhost' port='5432' user='myuser' password='mypassowrd'" camp_test.sqlite

4) register the layer for GeoNode using the updatelayers Django GeoNode command (using the virtual environment):

    manage.py updatelayers -f layer_test

Now the layer_test should be available in GeoNode.
Welcome to the arcpy-create-base-dataset wiki!

This project is designed to create base datasets for projects utilising ArcGIS 10.x , Arcpy and Python. The term "base" in the title, refers to baseline/basic dataset which would contain generic GIS layers (e.g. Roads, Railway line, Watercouses) needed to start a project.

This project came about from the need to automate the creation of project related datasets from statewide datasets.

Currently the project is only designed to use shapefiles or feature classes within an existing .gdb. 

Somethings for futures updates.

+ TODO: Add static map showing the extents of the data on the html catalog.
+ TODO: Add ability to include raster data to the .gdb.
+ TODO: Add more specific exception outputs that general users could under stand. This is mainly for catching errors if the .gdb already exist.
+ TODO: Look at replacing the hard coding of the source datasets within the data theme modules with possibly a csv style input/data source.



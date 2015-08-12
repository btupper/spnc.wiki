[NCML](http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/) leverages [THREDDS](http://www.unidata.ucar.edu/software/thredds/current/tds/) ability to transparently connect a user to a database as if working through a NetCDF file.  Deep down an NCML is just an XML file that the NetCDF-4 library navigates.

Our only experience with NCML is from [NASA's JPL PO.DAAC server](https://podaac.jpl.nasa.gov/).  We can get access to a suite of satellite data sampled at different times.

```R
library(raster)
library(gridExtra)
library(spnc)

bb <- c(-72,-63,39,46)

MUR_file <- 'http://thredds.jpl.nasa.gov/thredds/dodsC/ncml_aggregation/OceanTemperature/ghrsst/aggregate__ghrsst_JPL-L4UHfnd-GLOB-MUR.ncml'
MUR <- SPNC(MUR_file, bb = bb)
MUR
Reference Class: "MURSSTRefClass" 
#  flavor: source=MURSST type=raster local=FALSE 
#  state: opened 
#  bounding box: -72 -63 39 46 
#  VARS: analysed_sst analysis_error mask sea_ice_fraction 
#  DIMS: lat=16384 lon=32768 time=3963 
#  LON: [ -179.994995, 179.994995] 
#  LAT: [ -89.994499, 89.994499] 
#  TIME: [ 2002-06-01 09:00:00, 2013-04-06 09:00:00] 
```

Note that we have a host of times to choose from (3963 different times!)


Ocean Biology Processing Group [OBPG](http://oceancolor.gsfc.nasa.gov/cms/homepage) offers MODIS Aqua (MODISA) data among other data types.  They also provides a THREDDS catalog system to allow us to programmatically search their offerings.  We can use the R package [obpgcrawler](https://github.com/btupper/obpgcrawler) to programmatically find data and the use the [spnc](https://github.com/btupper/spnc) package to access the data.  Here is an example for MODISA.


First we set up and build a query looking for the most recent L3SMI 4km 8-day CHLA data.

```R
library(obpgcrawler)
library(spnc)
library(raster)

bb <- c(-72,-63,39,46)

query <- obpgcrawler::obpg_query(
   top = 'http://oceandata.sci.gsfc.nasa.gov/opendap/catalog.xml',
   platform = 'MODISA', 
   product = 'L3SMI',
   what = 'most_recent',
   greplargs = list(pattern='8D_CHL_chlor_a_4km', fixed = TRUE))
query
# $A20152012015208.L3m_8D_CHL_chlor_a_4km.nc
# Reference Class: "DatasetRefClass"
#   url: http://oceandata.sci.gsfc.nasa.gov/opendap/MODISA/L3SMI/2015/201/A20152012015208.L3m_8D_CHL_chlor_a_4km.nc
#   children: dataSize date access
#   dataSize:27881790
#   date:2015-08-12T23:46:06
#   serviceName:dap
#   urlPath:/MODISA/L3SMI/2015/201/A20152012015208.L3m_8D_CHL_chlor_a_4km.nc
```

Note that a *list* is returned so to get at the URL we must index into the query list.  Now we can create a SPNC object (in this case a L3SMI subclass).  Note that there are two items in the file and there is only one time 'slice'. 

```R
CHL <- spnc::SPNC(query[[1]]$url, bb = bb)
CHL
# Reference Class: "L3SMIRefClass" 
#   flavor: source=L3SMI type=raster local=FALSE 
#   state: opened 
#   bounding box: -72 -63 39 46 
#   VARS: palette chlor_a 
#   DIMS: eightbitcolor=256 lat=4320 lon=8640 rgb=3 
#   LON: [ -179.979172, 179.979172] 
#   LAT: [ 89.979164, -89.979179] 
#   TIME: [ 2015-07-20, 2015-07-20]
```

Finally we can get a Raster and display it.  Note that we display it logscaled.

```R
R <- CHL$get_raster(what = 'chlor_a')
raster::spplot(log10(R))
```
![MODIS CHL with Crawler](images/modis-chl-crawler.png)
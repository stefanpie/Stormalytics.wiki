# File Formats and Tools

Many different file formats are used in this project to represent data which can be manipulated by different tools. This pages aims to help clarify these different combinations.

## File Formats

Raw Level 2 Doppler Weather Radar Data:
* https://www.ncdc.noaa.gov/data-access/radar-data

NetCDF File Format:
* https://geoserver.geo-solutions.it/edu/en/multidim/netcdf/netcdf_basics.html
* https://unidata.github.io/netcdf4-python/netCDF4/index.html

GeoJSON:
* https://geojson.org/
* https://en.wikipedia.org/wiki/GeoJSON
* http://geojson.io
* https://macwright.org/2015/03/23/geojson-second-bite.html

HD5:
* https://en.wikipedia.org/wiki/Hierarchical_Data_Format
* https://www.h5py.org/
* http://matlab.izmiran.ru/help/techdoc/matlab_prog/ch_imp41.html

## Tools:

### Weather and Climate Toolkit (WCT)

Useful for viewing numerous weather data and formats, mainly NetCDF files and Doppler Weather radar data.

Link: https://www.ncdc.noaa.gov/wct/

### Panoply

Useful for viewing a tons of different, climate, weather, ocean, and satellite data. Super useful for generating plots / visualizing the data, and seeing how its structured. Great for viewing NetCDF files and associated variables / data arrays.

Link: https://www.giss.nasa.gov/tools/panoply/

### NetCDF Tools UI

Low level tool used for picking apart NetCDF files. Useful for debugging NetCDF files, viewing low level parameters / descriptions (data type, format, ...) for variables and arrays, and converting between different NetCDF file types / versions.

Link: https://www.unidata.ucar.edu/downloads/netcdf-java/index.jsp
# Using the Weather and Climate Toolkit (WCT)

Link: https://www.ncdc.noaa.gov/wct/

Source: NOAA's National Centers for Environmental Information (NCEI)

## Introduction
the Weather and Climate Toolkit (WCT) is a application created by NOAA to help visualize and analyze various forms of geospatial data including doppler weather radar data. The software runs as a java application on Windows, OSX, and Linux. It has to main elements: a GUI application and a command line tool.

### GUI Application

#### Data Selection / Loading
When you open the WCT normally you are launching the GUI application. The first step when the application launches is to load and select the data you would like to view. This is done using the data selector window which opens by default or can be opened by clicking the "Data" tab on the left side of the main window. Under the data selector window are multiple tabs for selecting data from different sources. The ones you would probably be using for this project are the "NOAA Big Data" tab to search/load data from the current archive of doppler level II radar data or the "Local Disk" tab to load data files form you computer. Once you specified the parameters for where WCT should load the files, you can click "List Files" to see all the possible data files you can load into the application. If you select one file in the list, you can load just that one file onto the map by clicking "Load". You can select multiple files and click "Animate" to run the animation wizard and generate an animated output. For both selection cases, you can click "Export" to open the export wizard and export the data into different formats. The command line version of the WCT is just this export feature in a command line interface.
## Folder Structure

Below is the file structure inside the TransitCenter folder required to run OpenTripPlanner. For conciseness, only the folders/files required to run OpenTripPlanner are shown below. 

```python
TransitCenter
├── __init__.py
├── config
│   ├── configfile.py # to make the config file
│   └── make_config.py
├── config.cfg 
├── data
│   ├── Boston
│   │   ├── input
│   │   │   ├── auto_travel_times
│   │   │   ├── boundary_data
│   │   │   │   ├── block_group_poly.geojson
│   │   │   │   ├── block_group_pts.csv
│   │   │   │   ├── country_boundaries.geojson
│   │   │   │   ├── region_boundary.geojson
│   │   │   │   ├── tract_poly.geojson
│   │   │   │   └── tract_pts.csv # fare calculator will only calculate tracts instead of block groups
│   │   │   ├── gtfs
│   │   │   │   ├── gtfs_realtime
│   │   │   │   └── gtfs_static # in here is where the feeds will be downloaded to
│   │   │   ├── osm_data
│   │   │   │   └── Boston.osm.pbf
│   │   │   └── population_data
│   │   └── otp
│   │       ├── graphs # where Graph.obj will be saved to
│   │       └── itinerary # where fare and travel times will be saved to
│   └── General
│       ├── banned_agencies.csv
│       ├── county_ids.csv
│       └── us-latest.osm.pbf # entire US osm file, required to make individual region osm
├── fare
│   ├── FareDB.db 
│   ├── FareDB.py
│   ├── __init__.py
│   ├── fare.py # fare calculator
│   ├── fare_insert.py
│   └── sample_test.py
├── gtfs
│   ├── __init__.py
│   └── gtfs_handler.py # gtfs downloader
├── otp
│   ├── __init__.py
│   ├── fare_otp.py # running otp to output fare
│   ├── otp-1.4.0-shaded.jar
│   ├── otp.py # building otp graph
│   ├── otp_handler.py # to get travel time matrix for single time bin
│   ├── otp_handler_rand8.py # to get travel time matrix for 8 random time bins
│   ├── otp_input # empty folder for the python scripts to temporarily move the required files to while running
│   └── otp_travel-times.py # script to for the python api
├── otp_main.py # script to run otp for multiple regions and time periods
├── otp_main_historical.py  # script to run otp for multiple regions and time periods for historical gtfs feeds
└── utils
    ├── __init__.py
    └── utils.py # downloads spatial data
```

## General Steps

1. Ensure the folder structure matches up with above.
2. Make the `config.cfg` file.  
2a. Get a transit feeds API key and write it in either the config file, or the script that makes the config file.
3. Install all the relevant python packages.  
3a. If you are planning to run the script to crop the osm file for a specific region, you'll also need to install `osmconvert`.
4. Download the required data into the data folder off google drive, or use `utils.py` to create the necessary data. Note that `utils.py` requires the `county_ids.csv` file to download everything.
5. Install Jython.

### To Produce Transit Travel Times

6. Run `otp_main.py` with the necessary arguments passed in.

### To Produce Fares

6. Run `gtfs_handler.py` to download the necessary GTFS feeds.
7. Run `otp.py` to build the OpenTripPlanner graph.
8. Run `fare_otp.py` with the necessary arguments passed in. Currently, there may be cases where the fare calculator fails to calculate a fare since it has not been fully tested. The script will save a json file containing the cases where the fare calculator failed.

In the future, I may create a script similar to `otp_main.py`, but for fares to have 1 script to build the graph, and run the calculations for all regions, periods and networks.

### To Produce Transit Travel Times for Historical GTFS Feeds

6. Run `otp_main_historical.py` with the necessary arguments passed in.

### To Produce Transit Travel Times for a Specific Period-Region combination.

6. Run `gtfs_handler.py` to download the necessary GTFS feeds.
7. Run `otp.py` to build the OpenTripPlanner graph.
8. Run `otp_handler_rand8.py` with the necessary arguments passed in.

### To Produce Transit Travel Times for a Specific Time-Region combination

6. Run `gtfs_handler.py` to download the necessary GTFS feeds.
7. Run `otp.py` to build the OpenTripPlanner graph.
8. Run `otp_handler.py` with the necessary arguments passed in.


<img width="877" height="797" alt="image" src="https://github.com/user-attachments/assets/c626184f-9c17-4a7b-9e81-74af11d9a0e7" />

## Select Base Population Data Files
The base population file refers to a population file that is generated as a starting point for the selected horizon year. Below is the screenshot of the population data processing dialog box.
There are two different ways to produce a base population file.

1. Select an (already generated) base population file
1. Interpolate a population file from two different horizon years.

<img width="569" height="503" alt="image" src="https://github.com/user-attachments/assets/60238315-a79f-4a37-be4f-ed3d6a2378f3" />

### Census Block Group File
This file includes all census blockgroups (2010 format) in PSRC region. It needs all attributes from the table blow. 
Columns | Description | Notes |
--------|-------------|-------|
GEOID10 | Census blockgroup ID for 2010 | primary key
OFM_persons | number of persons living in the GEOID10 | required, value can be zero
OFM_hhs | number of households living in the GEOID10 | required, value can be zero
OFM_groupquarters | number of persons living in the dorm | required, value can be zero

## Select PopSim control file template


## Processing Rules
### Processed_Parcel_Data
Data have already been in parcel data format.

### BKRCastTAZ_Format
Data are aggregated by BKRCast TAZ.

### BKR_Trip_Model_TAZ_Format.
Data are aggregated by BKR trip model TAZ.

### Keep_the_Data_from_the_Partner_City
Adopt the data from the partner city. There is no additional data processing required.

### Scale_by_Job_Category
Parcel data (job data) needs to be scaled by job category to match the inputs from partner cities.

### Scale_by_Total_Jobs_by_TAZ
Parcel data (job data) needs to be scaled by total jobs to match the inputs from partner cities.
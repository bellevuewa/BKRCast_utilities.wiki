This tool will:  
* create or select a base parcel file
* import partner city data
* apply scaling rules
* ensure consistency with the synthetic population

## Process Parcel Data from Partner Cities
<img width="790" height="704" alt="image" src="https://github.com/user-attachments/assets/0b4e72b1-acec-4467-b4d8-fa54cf52b510" />

### Select Base Parcel Data Files
The base parcel file refers to a parcel data file that is generated as a starting point for the selected horizon year. Below is the screenshot of the base parcel data processing dialog box.  
There are two different ways to produce a base parcel file.  
1. Select an (already generated) base parcel file
2. Interpolate a parcel file from two different horizon years.

<img width="628" height="453" alt="image" src="https://github.com/user-attachments/assets/da5f0f49-e393-412e-8c57-a06b62583a9e" />

## Processing Rule
> **An input file from a partner city should be selected before adding a processing rule.**  
Processing rules define **how incoming data is transformed into parcel format**.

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

## Sync Synthetic Population
Transfer number of households by parcel from synthetic population to the parcel file.

## Parcel-based Input Data Format
The following columns must be included in the file.   


Columns | Description | Notes |
--------|-------------|-------|
PSRC_ID | parcel ID | primary ID  
EMPEDU_P, EMPFOO_P, EMPGOV_P, EMPIND_P, EMPMED_P, EMPOFC_P, EMPOTH_P, EMPRET_P, EMPRSC_P, EMPSVC_P, EMPTOT_P | number of jobs by category | parcel data  
Jurisdiction | Jurisdiction | optional |  
BKRCastTAZ | TAZ ID | optional  
Subarea | Subarea ID | optional  
SubareaName | Subarea name | optional  


## BKRCastTAZ-based Input Data Format
The following columns must be included.

Columns | Description | Notes |
--------|-------------|-------|
BKRCastTAZ| BKRCast TAZ | primary ID  
ControlTotalJobs | Total Jobs by TAZ | 


## BKRTMTAZ-based Input Data Format
The following columns must be included.

Columns | Description | Notes |
--------|-------------|-------|
BKRTMTAZ| BKR Trip Model TAZ | primary ID  
ControlTotalJobs | Total Jobs by TAZ | 



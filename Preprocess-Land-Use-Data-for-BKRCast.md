
## Preprocess Interface
<img width="749" height="312" alt="image" src="https://github.com/user-attachments/assets/0140b0b9-7e2d-4a7a-916a-f424999f7e7f" />

Input file structure varies by jurisdiction. To preprocess for each jurisdiction, data scope (jurisdiction) and data type (SQFT data included) should be properly specified.   


Data Provider| Data Format |  Data Included | Coverage|
-------------|-------------|----------------|-------
Bellevue | Parcel Data | housing units, jobs, sqft | Bellevue only for future year, King county for base year
Kirkland | TAZ level by BKR trip model TAZ | housing units and jobs | Kirkland for base year and future year
Redmond | TAZ level by trip model TAZ or BKRCastTAZ | housing units and jobs | Redmond for base year and future year.


## Bellevue Input File

Columns | Description | Notes|
--------|-------------|------|
PSRC_ID | parcel id | primary key|
SQFT_EDU, SQFT_FOOD, SQFT_GOV, SQFT_IND, SQFT_MED, SQFT_OFF, SQFT_OTH, SQFT_RET, SQFT_RSV, SQFT_SERV, SQFT_TOTAL | SQFT by employment type | only available in base year|
JOBS_EDU, JOBS_FOOD, JOBS_GOV, JOBS_IND, JOBS_MED, JOBS_OFF, JOBS_OTH, JOBS_RET, JOBS_RSV, JOBS_SERV, JOBS_TOTAL  | Jobs by employment type |  |
UNITS_MF, UNITS_SF | housing units |  |


## Kirkland Input File


## Redmond Input File
Columns | Description | Notes|
--------|-------------|------|
BKRTMTAZ | TAZ by BKR trip model | summary by TM TAZ
ControlTotalJobs|Total jobs by TM TAZ | 
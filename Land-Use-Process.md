The Land Use Data Processing Tool is a PyQt6-based application designed to handle complex land use data workflows for the BKRCast model. 

To start the tool, run this command line in `BKRCast` virtual environment.  
`python land_use_data_processor.py`  

## Main Interface
<img width="749" height="308" alt="image" src="https://github.com/user-attachments/assets/cfa48d74-71ff-4ffa-ab4e-7e04792d0934" />

### Subarea File
The subarea file is saved [here](https://github.com/bellevuewa/BKRCast/blob/develop/inputs/subarea_definition/TAZ_subarea.csv).  
Attribute Name | Data Type | Value | Description
---------------|-----------|-------|-----------
Jurisdiction   | string | [`BELLEVUE, KIRKLAND, REDMOND, BellevueFringe, KirklandFringe, RedmondFringe, Rest of KC, External`]|
BKRCastTAZ | integer | 1..1530 | BKRCast TAZ ID
LUType | string | [`College, Elementary School, External, High School, Middle School, Park, Regular`] | land use type
Subarea | integer | 1..50 | Bellevue: 1..14; Kirkland: 15..29; Redmond: 30..40; Fringe: 41..50; 0: elsewhere
SubareaName | string | | subarea name 
PMA_ID | integer | 1, 2, 3 | Current PMA definition in Bellevue
PMA_NAME | string || PMA name
BKRDistrict | integer | | District used in Daysim BKR customization [here](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#taz-jurisdiction-subarea-and-other-districts)
DistrictFlowID | integer | 1..7 | used in Daysim output summary [here](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#taz-jurisdiction-subarea-and-other-districts)
Area
County


### Lookup file
The lookup file is saved [here](https://github.com/bellevuewa/BKRCast/blob/develop/inputs/model/parcel_TAZ_2014_lookup.csv).  

Attribute Name | Data Type | Value | Description
---------------|-----------|-------|-----------
TAZ  | integer | 1..3700 | PSRC 4K TAZ ID
park | 
acres | float | | area in acres
Jurisdiction  | string | [`BELLEVUE, KIRKLAND, REDMOND, BellevueFringe, KirklandFringe, RedmondFringe, Rest of KC, External`]|
BRKCastTAZ | integer | 1..1530 | BKRCast TAZ ID
LUTYPE_P | integer | | land use type [here](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#land-use-type)
GEOID10 | long integer | | census blockgroup ID in 2000 definition
X | float || x coordinate
Y | float || y coordinate
PSRC_ID | integer | | parcel ID in 2014 PSRC definition
BKRTMTAZ | integer || TAZ ID in BKR trip model definition

# Available Functions
## Data Preparation and Summary
### [Preprocess Land Use Data for BKRCast](Preprocess_Land_Use_Data_for_BKRCast)
Prepare input files from the partner cities for processing.

### Summarize a Parcel File
Summarize a parcel file.

### Summarize Synthetic Population
Summarize a synthetic population file.

## Parcel Data
### [Allocate Hhs to Parcel](Allocate_Hhs_to_Parcel)
Assign each synthesized household to parcel.

### [Assemble a New Parcel Data from Different Parcel Files](Assemble_New_Parcel_Data_from_Different_Parcel_Files)
Merge multiple parcel files from different cities. These parcel files should have the same data format, and no scaling and rounding are needed.

### [Process Parcel Data from Partner Cities](Process_Parcel_Data_from_Partner_Cities)
Create a complete parcel file from the inputs from partner cities. Inputs can be in different data format. 

## Synthetic Population
### [Generate Control File for PopSim](Generate_Control_File_for_PopSim)
Create control file for PopulationSim to generate synthetic population.  


### [WFH COB Method](WFH_COB_Method)
Identify telecommuting workers using the COB WHF method.
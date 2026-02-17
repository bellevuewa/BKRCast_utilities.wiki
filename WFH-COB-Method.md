To model work from home using the COB method, we need to identify who will work from home based on the assumed work from home rate. The interface for generating the work from home list is shown below.  

## Input Files
### WFH Rate File
The rate file includes the assumed WFH percent by BKRCast TAZ. 

Columns | Description | Notes |
--------|-------------|-------|
Jurisdiction | | optional
BKRCastTAZ | | required
LUType || optional
Subarea || optional
SubareaName | | optional
WokerAdjFactor | WFH percent assumed by TAZ | required

## Updated Synthetic Population .h5
The updated synthetic population h5 file is also generated with the identified workers who would work from home. 

## Work from Home File
The identified workers are also exported to the `converted_non_workers.csv`.  

Columns | Description | Notes |
--------|-------------|-------|
hhno | household id | required
pno | person id | required
hhtaz | household (BKRCast) TAZ | required
hhparcel | parcel ID| required
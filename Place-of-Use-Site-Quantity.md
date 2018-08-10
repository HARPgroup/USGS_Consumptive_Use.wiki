## Place-of-Use Quantity File Components


The Place-of-Use Quantity File is subsequent to the site and water-use site files. The template has 29 attributes (10 Mandatory, 16 conditionally mandatory, and 3 non-mandatory)

***

#### Important Links:
+ [Place-of-Use Quantity template](https://github.com/mccartma/USGS_Consumptive_Use/raw/master/USGS_NWIS/swuds-excel-templates/psite-quantity.xlsx)
+ [NWIS User Manual](https://pubs.usgs.gov/of/2005/1251/)

*Mandatory Information** | Non-Mandatory Data | Conditional Mandatory Data**
|:---:|:---:|:---:|


***

#### Place-of-Use Site Quantity Variables
Agency Code (C4)*|Site Number (C1)*|Year*|Place of Use Site Quantity Type Code*|Data Source Code*|Method Code*|Water Use Subtype Code*|Delete Record Indicator (Modify)|Accuracy Code*|Data Aging Code*|Calculated Flag**|Preferred Flag*|Published Date|Place of Use Site Quantity Comment|Annual Value**|Annual Reporting Unit Name**|Monthly Reporting Unit Name**|January Value**|February Value**|March Value**|April Value**|May Value**|June Value**|July Value**|August Value**|September Value**|October Value**|November Value**|December Value**
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|



***

#### Place-of-Use Site Quantity Attribute Dictionary 
Attribute Name | Definition | Data Entry Rules
|--------------|----------------------------------------|-----------------------------------------------------------------------|
Agency Code (C4)*|A code that references the agency or organization that is the source of the site data.|A site must exist in the NWIS site file and the SWUDS water-use site file before place-of-use site quantities can be entered. Place-of-use sites quantities include instream use, consumptive use, and recycled water. The ability to enter place-of-use site quantity data is dependent on site type. See place-of-use quantity code in the SWUDS glossary for a list of valid site types.
Site Number (C1)*|The site identification number.|A site must exist in the NWIS site file and the SWUDS water-use site file before place-of-use site quantities can be entered. Place-of-use sites quantities include instream use, consumptive use, and recycled water. The ability to enter place-of-use site quantity data is dependent on site type. See place-of-use quantity code in the SWUDS glossary for a list of valid site types.
Year*|The 4-digit calendar year associated with the data.|Enter the 4-digit calendar year. The year can not be greater than the current year.
Place of Use Site Quantity Type Code*|Place-of-use site quantity code. The place-of-use site quantity code describes the type of quantity that is being stored for the place-of-use site.|"The user must enter the place-of-use site quantity type code to indicate the type of data being stored.  The valid codes are CU-consumptive use, IU-instream use, and
RY-recycled water."
Data Source Code*|The agency code of the data source that compiled, measured, estimated, or otherwise provided the data.|Enter the agency code of the data source that provided the data. The system validates that the agency code is in the NWIS reference list AGENCY.
Method Code*|Measuring method code. Identifies the method used to either collect, measure, estimate, or otherwise derive a value. Multiple values for the same place-of-use site quantity code can be entered for unique combinations of data source code and measuring method. However, only one place-of-use site quantity code can be flagged as the preferred value, see preferred value.|"The measuring method code must be a valid  code in reference list MEAS_METH_CD. 
The method can be unknown (UNKN) or unspecified (UNSP)."
Water Use Subtype Code*|Water Use Subtype Code. Water use subtype code associated with the data. The code may or may not match the national water use category code found in the site file. The national water use category code in the site file represents the present day use. The code entered with the water quantity data represents historic use.|The national water use category code reference list, table NAT_WATER_USE_CD, is used to validate codes that are used for the water use subtype code. However, the National Water Use Code of TE, Thermolectric Power, is not valid for Water Use Subtype. For water use subtype the code TE was replaced with PO and PC. PO is used for Thermoelectric Once-through cooling and PC is for Thermoelectric Circulation cooling. For thermoelectric power the code TE is entered as a national water use category code in the site file whereas the codes PO and PC ( water use subtype codes) are used when entering water quantity data. Consumptive use. The quantity-of-water consumptively used at a site. Consumptive- use data can be entered on all Facilities except for hydroelectric power plants. Instream use. The quantity-of-water used instream. The site must be defined as a hydroelectric power plant having instream use. Recycled water. The quantity-of-water recycled at a site. For example, a power plant can recycle water for cooling. Recycled water data can only be stored where the Water-Use SubType Code is set to Thermoelectric Circulation cooling (PC), Thermoelectric Once-through cooling (PO), Industrial (IN), Commercial (CO), Mining (MI), or Remediation (RM).
Delete Record Indicator (Modify)|The delete record indicator is used in modify transactions to indicate which records should be deleted.|Enter site number, site agency code, national water-use category code, place-of-use site quantity type code, data source, measuring method, year, and a value of '$' or '*' for delete record indicator. All data (annual and monthly values) associated with this record will be deleted.
Accuracy Code*|Accuracy code. A 1-character alphabetic code indicating the accuracy of the method used by a facility to measure a total amount of water.|The user must enter an accuracy code when adding data for a given record for the first time.  The values for accuracy code are E-excellent, G-good, F-fair, P-poor, and U-unspecified.
Data Aging Code*|The data aging code associated with 12 monthly values and an annual value for a calendar year.|The system defaults the aging code to working (W). You can also enter aging code as either accepted-as-reported without validation (O), or approved and ready for publication (A). The aging code must be set.
Calculated Flag**|Calcuated flag. A value of "Y" means the annual value was not entered. The system calculates and stores the annual value from the monthly values.|If the calculated flag is set to "Y" then 12 monthly values must be entered. If the value for a month is zero then enter 0 for that month. Or enter "N" to enter the annual value and not have the system calculate it.
Preferred Flag*|Place-of-use site quantity preferred flag. Indicates whether a value is a preferred value.|The user may set the preferred flag.  If the preferred flag is not set on the Add transaction, the setting will default to N (not preferred).  Only one preferred record can exist for a given site, data source code, measuring method, and year combination. Set the value to "Y" to mark a record as preferred.
Published Date|Place-of-use site quantity data publish date. This is the date the data was first published.|The user may enter the date the place-of-use site quantity data was published.  The date must be entered as YYYYMMDD.  The date will then be parsed out by the application and stored in a date field.  The date published must be equal to or less than the date the record was entered.  Only the user nwis or a dba user can delete the publishing date.
Place of Use Site Quantity Comment|Annual comment text. A 255 character free-format comment can be entered for each set of 12 monthly values and an annual value.|The user may enter a comment for a given water quantity record.  The comment must not be greater than 255 characters.
Annual Value**|Annual place-of-use site quantity value. The annual place-of-use site quantity value is expressed in the units of the original measurement. The annual value represents the quantity for a calendar year. The user can enter the annual value in any one of the supported units.|The user must enter at least one original or reported monthly value or an annual value. Place-of-use site quantity values are positive values.
Annual Reporting Unit Name**|The reporting unit abbreviation for the annual reported or original value.|The system verifies the annual reporting unit against the NWIS reference list table WU_UNIT. Enter the report unit abbreviation (water unit abbreviation text, wu_unit_abbrv_tx). For example, enter Mgal/d for million gallons per day.  The system checks for the existence of a reporting unit value. If annual values are entered then enter the report unit.
Monthly Reporting Unit Name**|The reporting unit abbreviation for the monthly reported or original values.|The system verifies the monthly reporting unit against the NWIS reference list table WU_UNIT. Enter the report unit abbreviation (water unit abbreviation text, wu_unit_abbrv_tx). For example, enter Mgal/d for million gallons per day.  The system checks for the existence of a reporting unit value. If monthly values are entered then enter the report unit.
January Value**|The reported or original value for the month of January  entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
February Value**|The reported or original value for the month of February entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
March Value**|The reported or original value for the month of March entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
April Value**|The reported or original value for the month of April entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
May Value**|The reported or original value for the month of May entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
June Value**|The reported or original value for the month of June entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
July Value**|The reported or original value for the month of July entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
August Value**|The reported or original value for the month of August entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
September Value**|The reported or original value for the month of September entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
October Value**|The reported or original value for the month of October entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
November Value**|The reported or original value for the month of November entered by the user.|The user must enter at least one original or reported monthly value or an annual value.
December Value**|The reported or original value for the month of December entered by the user.|The user must enter at least one original or reported monthly value or an annual value.

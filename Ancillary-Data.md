### Link to [ancillary excel spreadsheet](https://github.com/mccartma/USGS_Consumptive_Use/blob/master/USGS_NWIS/swuds-excel-templates/ancillary.xlsx?raw=true)

*Mandatory Information** | Non-Mandatory Data | Conditional Mandatory Data**
|:---:|:---:|:---:|

### Ancillary Data Tab

Variable| Description|
|---|------------------------------------------------------------------------------|
Agency Code (C4)* | Mandatory (red text) for add and modify. 3-5 characters. Example: "USGS". The agency or organization that is the source of the SITE data.  Enter, left justified. The code must exist in reference list AGENCY. Email for assistance:  GS-W HELP GWSI. Can be set as User Preference (Click Tools, then Preferences)
Site Number (C1)* | Mandatory (red text) for add and modify. 8 - 15 characters. Unique site identification number. For ground-water sites, this is a 15-digit identification number assigned to the site, and contains no blanks or alphabetic characters. For surface-water sites, an 8- to 14-digit downstream order number is usually used for sites.  Downstream order numbers also may be assigned to Spring, Outfall, and Surface-Water Diversion sites where water-use data are collected. For aggregate ground water, aggregate surface water, and facility site types, use a 10 to 15- digit number. The identifier should begin with the number ‘9’, followed by the state numeric FIPS code, plus 7 to 12 digits that constitute a unique ID. |
Year* | Mandatory (red text) for add and modify.  4 numeric characters. Enter a four-digit year.
Delete Record Indicator (Modify) | Non-mandatory (black text). 1 character.  Entering a $ will delete the data associated with this record.
Ancillary Type Code*| Mandatory (red text) for add and modify. 2 characters. The codes are: NE - Number of employees, AC - Acres irrigated, PP - Power production, PR - Production.
Ancillary NAICS Code* |Mandatory (red text) for add and modify. 2-6 digits. The North American Industry Classification System, 2000, (NAICS) is a new system for classifying industries and business establishments.  Enter NAICS code for current production. For more information see http://www.census.gov/epcd/www/naics.html (Accessed 08/29/2002). Do not enter leading zeros when entering NAICS codes.
Ancillary SIC Code|Non-mandatory (black text). 4 characters. The Standard Industrial Classification Code, 1987,  (SIC) is an industry classification system.  NAICS codes have replaced SIC code, but the SIC code field is provided for backward compatability.  Append 0 to SIC codes to make the codes a full 4 digits long;for example, a 3-digit SIC code such as 201 must be changed to 2010 if the full 4-digit SIC is not known.
Data Source Code | Non-Mandatory (black text).  3-5 numeric characters.  Example: "USGS".  The agency or organization that is the source of the ANCILLARY data.  Enter, left justified. The code must exist in reference list AGENCY. Email for assistance:  GS-W HELP GWSI. Can be set as User Preference (Click Tools, then Preferences).
Annual Value** |Conditional Mandatory (blue text). 1-12 numeric characters of a yearly value. The annual value represents the quantity for a calendar year.  It is expressed in the units of the original measurement.
Reporting Unit Name**| Conditional Mandatory (blue text).  1-20 characters.  Enter the report unit abbreviation, for example GWh for gigawatts per hour. Or Count for the number of livestock.
Ancillary Comment | Non-mandatory (black text). 1-255 characters.
January Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of January.
February Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of February.
March Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of March.
April Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of April.
May Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of May.
June Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of June.
July Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of July.
August Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of August.
September Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of September.
October Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of October.
November Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of November.
December Value** | Conditional Mandatory (blue text). 1-12 numeric characters for the month of December. 


### Source Agency Code Tab
Agency Codes in Use as Source Agency Code (C4)

Code| Name
|:---:|:---:|
MD058|Maryland Department of the Environment, Water Use Conveyance
USAID|U.S. Agency for International Development
USEPA|U.S. Environmental Protection Agency
USGS|U.S. Geological Survey

### Ancillary Type Code Tab


Code|Name|Description
|:---:|:---:|:---:|
PP| Power Production|Power Production
AC| Acres Irrigated| Irrigated acres by crop type
NE| Number of Employees | Number of employees
PR| Production | Product production






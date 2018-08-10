## Population Served File Components

The population file is subsequent to the site and water-use site files. The template contains two sub categories: population self-served and population served. Population self-served contains 8 attributes (5 mandatory, 1 conditionally mandatory, and 2 non-mandatory). The population served subcategory contains 24 attributes (5 mandatory, 16 conditionally mandatory, and 3 non-mandatory)

***

#### Important Links:
+ [Population Served template](https://github.com/mccartma/USGS_Consumptive_Use/raw/master/USGS_NWIS/swuds-excel-templates/population.xlsx)
+ [NWIS User Manual](https://pubs.usgs.gov/of/2005/1251/)

*Mandatory Information** | Non-Mandatory Data | Conditional Mandatory Data**
|:---:|:---:|:---:|

***
#### Population Self-Served Variables 
Agency Code (C4)*|Site Number (C1)*|Delete Record Indicator (Modify)|Year*|Population Type Code*|Data Source Code*|Total Population Self Served**|Pop Self Served Comment
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:-----:|

#### Population Served Variables 
Agency Code (C4)*|Site Number (C1)*|Delete Record Indicator (Modify)|Year*|Ground-Water Factor|Population Served Type*|State FIPS Code**|County FIPS Code**|Hydrologic Unit Code**|Data Source Code*|Annual Population**|January Population**|February Population**|March Population**|	April Population**|	May Population**|	June Population**|July Population**|	August Population**|September Population**|October Population**|November Population**|December Population**|Pop-Served Comment|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|



***
#### Population Self-Served Attribute Dictionary
Attribute Name | Definition | Data Entry Rules
|--------------|----------------------------------------|-----------------------------------------------------------------------|
Agency Code (C4)*|A code that references the agency or organization that is the source of the site data.|A site must exist in the NWIS site file and the SWUDS water-use site file before population served data can be entered. The site must be a place of use aggregate user site. Use the national water-use category code of DO to enter domestic populations on self supply. Use the national water-use category code of ST to enter domestic populations on septic systems. The state, county, and hydrologic unit entered in the site file represents the geographic area of the population.
Site Number (C1)*|The site identification number.|A site must exist in the NWIS site file and the SWUDS water-use site file before population served data can be entered. The site must be an aggregate water-use establishment (site type code of AW). Use the national water-use category code of DO to enter domestic populations on self supply. Use the national water-use category code of ST to enter domestic populations on septic systems. The state, county, and hydrologic unit entered in the site file represents the geographic area of the population.
Delete Record Indicator (Modify)|The delete record indicator is used in modify transactions to indicate which records should be deleted.|Enter site number, site agency code, population type code = SS or SP, year, and a value of '$' or '*' for delete record indicator. Then this record will be deleted.
Year*|Self-supplied population year. The year for which the self-supplied population data applies.|Four-digit calcendar year. Must be equal to or less than the current year.
Population Type Code*|A code indicating whether the population is self supplied or self septic. Enter "SS" to enter a self supplied population value. And enter "SP" to enter a value for population on septic system.|Must be the value "SS" (self supplied) or "SP" (self septic).
Data Source Code*|The agency code that represents the organization that was the source of the data.|The data source is mandatory. Enter the agency code that represents the data source. The code must be no greater than 5 characters and must be a valid code in the NWIS AGENCY reference list.
Total Population Self Served**|Self supplied population. The estimated self-supplied population.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
Pop Self Served Comment|Self-supplied comment text.|Free format comment field. Can not exceed 255 characters.

#### Population Served Attribute Dictionary
Attribute Name | Definition | Data Entry Rules
|--------------|----------------------------------------|-----------------------------------------------------------------------|
Agency Code (C4)*|A code that references the agency or organization that is the source of the site data.|A site must exist in the NWIS site file and the SWUDS water-use site file before population served data can be entered. The site has to be a place of use site having a place of use type code of either distribution system (DI), collection system (CS), water treatment plant (WT), or wastewater treatment plant (WW).
Site Number (C1)*|The site identification number.|A site must exist in the NWIS site file and the SWUDS water-use site file before population served data can be entered. The site must be one of the following site types: water distribution system (FA-WDS),  water treatment plant (FA-WTS),  wastewater treatment plant (FA-WWTP), sewer (FA-SEW), or combined sewer (FA-CS).
Delete Record Indicator (Modify)|The delete record indicator is used in modify transactions to indicate which records should be deleted.|Enter site number, site agency code, population served type code = TOT, year, and a value of '$' or '*' for delete record indicator. All total population served (annual and monthly values) associated with this record will be deleted. Enter site number, site agency code, population served type code = SUB, state FIPS code, county FIPS code, hydrologic unit code, year and a value of ''$' or '*' for delete record indicator. All population served data for the state, county and hydrologic unit (annual and monthly values) associated with this record will be deleted.
Year*|The year in which annual population-served data was recorded.|Enter a 4-digit year. Must be equal to or less than the current year.
Ground-Water Factor|Annual percent population-served by ground water.|Enter the value as a percent. The system will subtract the value from 100 to calculate the percent population served by surface-water. Valid range of values are: (integers 0 to 100). The value must be positive.
Population Served Type*|The code indicating the type of population served data stored.  The code TOT represents total population served.  The code SUB represents subtotal or aggregate population served. Total population served represents the population served within the total service area by a distribution system, collection system, water treatment plant, or wastewater treatment plant. Therefore, the county and hydrologic unit are not entered with total population served, since a service area can be located in more than one county or hydrologic unit.  Sub population served represents the population served for a specific state, county, and hydrologic unit. Sub-areas boundaries are described by the area incompusing the intersection of hydrologic units and United State's counties. Sub population served represents the population served for a specific state, county, and hydrologic unit piece of a service area. Service areas are represented by entering a distribution system, collection system, water treatment plant, or wastewater treatment plant place of use site.|Must be the value TOT or SUB.
State FIPS Code**|State FIPS code. Identifies the state  component of the geographic area that the population served value represents.|The state FIPS code must exist in reference list STATE.  State FIPS code is mandatory for population-served for sub areas. State is not entered for total population served.
County FIPS Code**|County FIPS code. Identifies the county component of the geographic area that the population served value represents.|The county FIPS code must exist in reference list STATE_COUNTY. County FIPS code is mandatory for population-served for sub areas. County is not entered for total population served.
Hydrologic Unit Code**|Hydrologic unit code. Identifies the hydrologic unit component of the geographic area that the population served  value represents.|The hydrologic unit code must exist in reference list STATE_HUC. Hydrologic unit code  is mandatory for population-served for sub areas. Hydrologic unit code is not entered for total population served.
Data Source Code*|The agency code that represents the organization that was the source of the data.|The data source is mandatory. Enter the agency code that represents the data source. The code must be no greater than 5 characters and must be a valid code in the NWIS AGENCY reference list.
Annual Population**|Annual population-served value.  An estimate of the number of people served in a particular year. Population served (population served by public-supply system) represents the retail population served. Population served by wholesale customers of the system are not included.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
January Population**|The population-served value for the month of January.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
February Population**|The population-served value for the month of February.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
March Population**|The population-served value for the month of March.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
April Population**|The population-served value for the month of April.	|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
May Population**|The population-served value for the month of May.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.	
June Population**|The population-served value for the month of June.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
July Population**|The population-served value for the month of July.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.	
August Population**|The population-served value for the month of August.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
September Population**|The population-served value for the month of September.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
October Population**|The population-served value for the month of October.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
November Population**|The population-served value for the month of November.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
December Population**|The population-served value for the month of December.|Positive integer value in the range 0 through 2147483647. Do not include commas in the values.
Pop-Served Comment|Population-served comment text. A comment about the population-served date entered for that year.|Free format comment field. Up to 255 characters can be entered.







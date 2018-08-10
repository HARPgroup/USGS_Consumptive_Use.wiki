## Thermoelectric File Components

The Thermoelectric File is dependent on the site and water-use site files. The template contains 7 attributes (4 mandatory and 3 non-mandatory).


***
#### Important Links:
+ [Thermoelectric template](https://github.com/mccartma/USGS_Consumptive_Use/raw/master/USGS_NWIS/swuds-excel-templates/thermo-fuel.xlsx)
+ [NWIS User Manual](https://pubs.usgs.gov/of/2005/1251/)

*Mandatory Information** | Non-Mandatory Data | Conditional Mandatory Data**
|:---:|:---:|:---:|

***

#### Thermoelectric Variables
Agency Code (C4)*|Site Number (C1)*|Delete Record Indicator (Modify)|Fuel 1 Code*|Fuel 2 Code|Fuel 3 Code|Cooling Method Code*
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|


***

#### Thermoelectric Attribute Dictionary 
Attribute Name | Definition | Data Entry Rules
|--------------|----------------------------------------|-----------------------------------------------------------------------|
Agency Code (C4)*|A code that references the agency or organization that is the source of the site data.|The site (site number and agency code) must exist in the site and water-use site files prior to associating thermoelectric fuel records to sites.
Site Number (C1)*|The site identification number.|The site (site number and agency code) must exist in the site and water-use site files prior to associating thermoelectric fuel records to sites.
Delete Record Indicator (Modify)|The delete record indicator is used in modify transactions to indicate which records should be deleted from the database.|On a modify operation the delete record indicator can be set to the value '$' or '*' to indicate the thermoelectric fuel  that should be deleted.  One needs to specify the site number, agency code, and a '$' or '*' for delete record indicator.
Fuel 1 Code*|Thermoelectric fuel code.|The thermoelectric fuel code must be a valid code found in the NWIS reference list FUEL_CD.

Fuel 2 Code|Thermoelectric fuel code.| The thermoelectric fuel code must be a valid code found in the NWIS reference list FUEL_CD.
Fuel 3 Code|Thermoelectric fuel code.| The thermoelectric fuel code must be a valid code found in the NWIS reference list FUEL_CD.
Cooling Method Code*|Cooling method code. Primary method used to cool water at a thermoelectric power plant.|The system checks the NWIS site file to validate that the site type was marked as a thermoelectric plant. The system validates the cooling method code using the reference list table COOLING_METH_CD. In addition, the national water-use category code (nat_water_use_cd) that was entered in the NWIS site file must be set to thermoelectric (TE).


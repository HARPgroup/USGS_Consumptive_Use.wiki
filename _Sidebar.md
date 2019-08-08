# USGS Consumptive Use

[Introduction][Home]

### **Current Focus**
* [Workflow (Dec 2018 thru Feb 2019)](https://github.com/mccartma/USGS_Consumptive_Use/wiki/Workflow-(Dec-2018-thru-Feb-2019))

### **Energy Facilities**
* [Fuel-Type](https://github.com/mccartma/USGS_Consumptive_Use/wiki/Energy-Fuel-Types)

***
### **Data Sources**
#### Discharges
* **Source:** [Enforcement and Compliance History Online](https://echo.epa.gov/) (ECHO)
* **Permitting Source:** Virginia Department of Environmental Quality - [Virginia Pollutant Discharge Elimination System Permit Program](https://www.deq.virginia.gov/Programs/Water/PermittingCompliance/PollutionDischargeElimination.aspx)

#### Withdrawals
* **Source:** Virginia Department of Environmental Quality
* **Permitting Source:** Virginia Department of Environmental Quality - [Office of Water Supply](https://www.deq.virginia.gov/Programs/Water/WaterSupplyWaterQuantity.aspx)
* [Manual Correction of Suspicious VWUDS Source Coordinates]

#### Quality Assurance and Control (QA/QC)
* [Flagging Mechanisms: VPDES Database]
* [Flagging Mechanisms: VWUDS Database]
* [ECHO QAQC Script]
* [VWUDS QAQC Script]
* [Outfall Types]

#### Matched Facilities
* [VPDES-VWUDS Matches]
* [Matching Script]


***

### **Scripts**
#### Code
* [ECHOInterface.md]
* [ECHO_Timeseries.md]
* [VA_Statewide_Consumptive_Use]
* [VA_HUC6_Consumptive_Use]
* [VA_HUC8_Consumptive_Use]
* [VA_HUC10_Consumptive_Use]
* [VA_HUC12_Consumptive_Use]
* [VA_County_Consumptive_Use]
* [ECHO_VAHydro_Import]
* [Mann_Kendall]

#### Data Dictionaries
* [ECHOInterface.R]
* [ECHOvsVPDES.R]
* [ECHO_Timeseries.R]


***

#### ECHO to VAHydro Importing
* [Mapping Structure]
* [Mapping Diagrams]

***

### Exporting Water Use Data to NWIS SWUDS
* [Site Specific Water Use Data System (SWUDS)]
* [USGS Water Use Databases]
* [VAHydro Drupal Entities]

#### SWUDS Mapping in VAHydro
+ [Baseline Standards]
+ [Mapping]

#### SWUDS Templates (irrelevant)
+ [Site]
+ [Owner]
+ [Contact]
+ [Permit]
+ [Water-Use Site]
+ [Conveyance]
+ [Water-Quantity]
+ [Place-of-Use Site Quantity]
+ [Population Served]
+ [Ancillary Data]
+ [Thermoelectric-Fuel]

#### VAHydro System Integration
+ [Drupal/Linux Directories and Versions](vahydro_link_structure)

[Home]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Home
[ECHOInterface.md]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Mark-Down-Documents:-ECHOInterface.R
[ECHO_Timeseries.md]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/ECHO_Timeseries.md
[ECHOInterface.R]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Data-Dictionaries:-ECHOInterface.R
[ECHOvsVPDES.R]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Data-Dictionaries:-ECHOvsVPDES.R
[ECHO_Timeseries.R]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Data-Dictionary:-ECHO_Timeseries
[Mapping Structure]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/ECHO-to-VAHydro:-Mapping
[Mapping Diagrams]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/ECHO-to-VAHydro:-Mapping-Diagrams
[Flagging Mechanisms: VPDES Database]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/QA-QC:-Flagging-Suspicious-Entries
[Site Specific Water Use Data System (SWUDS)]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Site-Specific-Water-Use-Data-System-(SWUDS)
[USGS Water Use Databases]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/USGS-Water-Use-Databases

[VAHydro Drupal Entities]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/VAHydro-Drupal-Entities

[Manual Correction of Suspicious VWUDS Source Coordinates]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Manual-Correction-of-Erroneous-VWUDS-Source-Coordinates

[Site]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Site
[Ancillary Data]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Ancillary-Data
[Contact]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Contact
[Conveyance]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Conveyance
[Owner]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Owner
[Permit]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Permit
[Water-Use Site]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Water-Use-Site
[Water-Quantity]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Water-Quantity
[Place-of-Use Site Quantity]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Place-of-Use-Site-Quantity
[Population Served]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Population-Served
[Thermoelectric-Fuel]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Thermoelectric-Fuel
[Mapping]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Mapping
[Baseline Standards]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/NWIS-Baseline-Standards

[VPDES-VWUDS Matches]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Matches

[Flagging Mechanisms: VWUDS Database]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Flagging-Mechanisms:-VWUDS-Database

[ECHO QAQC Script]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/ECHO_QAQC.R
[VWUDS QAQC Script]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/VWUDS_QAQC.R
[VA_Statewide_Consumptive_Use]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/VA_Statewide_Consumptive_Use.R
[VA_HUC6_Consumptive_Use]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/VA_HUC6_Consumptive_Use.R
[VA_HUC8_Consumptive_Use]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/VA_HUC8_Consumptive_Use.R
[VA_HUC10_Consumptive_Use]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/VA_HUC10_Consumptive_Use.R
[VA_HUC12_Consumptive_Use]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/VA_HUC12_Consumptive_Use.R
[VA_County_Consumptive_Use]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/VA_County_Consumptive_Use.R
[ECHO_VAHydro_Import]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/ECHO_VAHydro_Import.R
[Mann_Kendall]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/Mann_Kendall.R

[Matching Script]:https://github.com/mccartma/USGS_Consumptive_Use/blob/master/Code/Facility_Matching.R

[Outfall Types]:https://github.com/mccartma/USGS_Consumptive_Use/wiki/Outfall-Types
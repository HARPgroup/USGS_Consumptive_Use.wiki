https://docs.google.com/spreadsheets/d/17Y5LIiWG7udu9PFrVuGOKUJq1apJs4OtgO_RpAkXqok/edit?usp=sharing

## Required Files to Map Data in SWUDS

### Site File 

Agency Code | Site Number | Station Name | Facility Number | Admin Number | Site Type Code | Latitude | Longitude | Coordinate Accuracy | Coordinate Datum | Coordinate Method | District Code | State FIPS Code | County FIPS Code | Country Code | Hydrologic Unit Code | National Water Use Code | Primary Use of Site | Time Zone Code | Daylight Savings Time Flag
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

#### Example: Ground Water Withdrawal: Tyson Farms, Inc. Source #4
Agency Code | Site Number | Station Name | Facility Number | Admin Number | Site Type Code | Latitude | Longitude | Coordinate Accuracy | Coordinate Datum | Coordinate Method | District Code | State FIPS Code | County FIPS Code | Country Code | Hydrologic Unit Code | National Water Use Code | Primary Use of Site | Time Zone Code | Daylight Savings Time Flag
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
VA087 | 15  | 65980  | Well | 37.88931 | -75.56275 | WGS84 | 51 | 51 | 001 | US | #4| 02080111 | Industrial | Withdrawal | ???
DH Feature: HydroID - Unique Feature ID (DEQ ID of Source)| (facility link) DH Feature: HydroID - Unique Feature ID (Facility ID)|(Fac-Org) DH AdminReg Feature: Dh adminreg feature ID (Admin ID)|(facility link) DH Feature: ftype | Field: Geometry (Latitude) | Field: Geometry (Longitude) | WGS84 | 51 | 51 | Intersect with County FIPS | US | DH Feature: Feature Name (Source Name)| Intersect with HUC Boundaries | (facility link) DH Feature: ftype | If source type is well or surface water intake, then primary Use is Withdrawal| Intersect with Aquifers


***

### Information about water systems and facilities

Facility HydroID | Admin ID | Facility Name | Type of Facility | State | County | HUC Code | Water Use Category | Permitting Agency | Type of Permit | Permit Number 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|


#### Example: Tyson Farms, Inc.

Facility HydroID | Admin ID | Facility Name | Type of Facility | State | County | HUC Code | Water Use Category | Permitting Agency | Type of Permit | 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
67016  | 65980  | Tyson Farms, Inc. | Industrial | 51 | 001 | 02080111 | Industrial | VA087 | Allocation/Withdrawal | 
(facility link) DH Feature: HydroID - Unique Feature ID (Facility ID) | (Fac-Org) DH AdminReg Feature: Dh adminreg feature ID (Admin ID) | (facility link) DH Feature: Feature Name | (facility link) DH Feature: ftype| 51 | (facility link) dH Feature: Link Facility to usafips (Locality)| Intersect with HUC Boundaries | (facility link) DH Feature: ftype | VA087 | ??? |


***

### Annual and monthly water-use data

From Site HydroID | From Facility HydroID | To Unique HydroID | Water Quantity Code | Water Type Code | Water Use Category | Year | Annual Reporting Units| Annual Value| Monthly Reporting Units | Jan Value | Feb Value | Apr Value | May Value | Jun Value | Jul Value | Aug Value | Sep Value | Oct Value | Nov Value | Dec Value 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

#### Example 

For a withdrawing file, the from unique site will be the source ID and the to ID will be the facility level ID. 

From Site HydroID | From Facility HydroID | To Unique HydroID | Water Quantity Code | Water Type Code | Water Use Category | Year | Annual Reporting Units| Annual Value| Monthly Reporting Units | Jan Value | Feb Value | Apr Value | May Value | Jun Value | Jul Value | Aug Value | Sep Value | Oct Value | Nov Value | Dec Value 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|
15  | 67016 | 67016 | Withdrawal | Ground Water | Industrial | 2011 | Mgal/Y| 115.99| Mgal/M | 10.2 | 8.66 | 9.79 | 8.47 | 9.35 | 12.2 | 11.17 | 9.44 | 10.06 | 9.32 | 8.42 | 8.91
DH Feature: HydroID - Unique Feature ID (DEQ ID of Source)| (facility link) DH Feature: HydroID - Unique Feature ID (Facility ID)|(facility link) DH Feature: HydroID - Unique Feature ID (Facility ID)| Depends on View: Withdrawal/Discharge/Delivery | DH Feature: Bundle (Source Type)| (facility link) DH Feature: ftype | DH Timeseries: tstime (Date) | Mgal/Y|Sum of DH Timeseries: tsvalues |Mgal/m | DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) 



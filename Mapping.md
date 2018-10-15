
## Required Files to Map Data in SWUDS

### Information about water sources and return points

Unique Site ID | HydroID | Facility ID | Site Type | Latitude | Longitude | Coordinate Datum | District Code | State FIPS Code | County FIPS | Country Code | Station Name | HUC Code Water Use Category | Primary Use | Aquifer
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

#### Example
Unique Site ID | HydroID | Facility ID | Site Type | Latitude | Longitude | Coordinate Datum | District Code | State FIPS Code | County FIPS | Country Code | Station Name | HUC Code Water Use Category | Primary Use | Aquifer
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
375318075334404 | 15 | 67016 | Well (GW) | 37.88931 | -75.56275 | WGS84 | 51 | 51 | 001 | US | Tyson Farms, Inc. #4 | 02080111 | Industrial | Withdrawal | ???
Lat/Long in Decimal Degrees + site number | VA Hydro Facility ID |DH Feature: HydroID | (facility link) DH Feature: ftype | Field: Geometry (Latitude) | Field: Geometry (Longitude) | WGS84 | 51 | 51 | dH Feature: Link Facility to usafips | US | (facility link) DH Feature: Feature Name  + DH Feature: Feature Name | ??? | (facility link) DH Feature: ftype | Withdrawal | ???


***

### Information about water systems and facilities

Unique ID | Facility ID | Facility Name | Type of Facility | State | County | HUC Code | Water Use Category | Permitting Agency | Type of Permit | Permit Number 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|


#### Example

Unique ID | Facility ID | Facility Name | Type of Facility | State | County | HUC Code | Water Use Category | Permitting Agency | Type of Permit | Permit Number 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
3753180753344 | 67016 | Tyson Farms, Inc. | Industrial | 51 | 001 | 02080111 | Industrial | VA087 | Allocation/Withdrawal | GW0049900
Lat/Long in Decimal Degrees | VA Hydro Facility ID | (facility link) DH Feature: Feature Name | 51 | 51 | dH Feature: Link Facility to usafips | ??? | (facility link) DH Feature: ftype | VA087 | ??? | (permit link) dH AdminReg Feature: Permit ID 


***

### Annual and monthly water-use data

From Unique Site ID | From HydroID | To Unique Site ID | Water Quantity Code | Water Type Code | Water Use Category | Year | Monthly Reporting Units | Jan Value | Feb Value | Apr Value | May Value | Jun Value | Jul Value | Aug Value | Sep Value | Oct Value | Nov Value | Dec Value 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

#### Example 

For a withdrawing file, the from unique site will be the source ID and the to ID will be the facility level ID. 

From Unique Site ID | From HydroID | To Unique Site ID | Water Quantity Code | Water Type Code | Water Use Category | Year | Monthly Reporting Units | Jan Value | Feb Value | Apr Value | May Value | Jun Value | Jul Value | Aug Value | Sep Value | Oct Value | Nov Value | Dec Value 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
375318075334404 | 15 | 3753180753344 | Withdrawal | Ground Water | Industrial | 2011 | Mgal/M | 10.2 | 8.66 | 9.79 | 8.47 | 9.35 | 12.2 | 11.17 | 9.44 | 10.06 | 9.32 | 8.42 | 8.91
Lat/Long in Decimal Degrees + source number | DH Feature: HydroID | Withdrawal | GW | (facility link) DH Feature: ftype | DH Timeseries: tstime (Date) | Mgal/m | DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) |DH TimeSeries: tsvalue (Million Gallon/Month) 



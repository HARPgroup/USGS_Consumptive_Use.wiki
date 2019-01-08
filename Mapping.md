
## Required Files to Include in NWIS SWUDS Export

The tables below include the mapping used in VAHydro to obtain the required export information. 

### Google Doc Examples
+ [Examples from Katherine Paybins](https://docs.google.com/spreadsheets/d/17Y5LIiWG7udu9PFrVuGOKUJq1apJs4OtgO_RpAkXqok/edit?usp=sharing)

### Site Files
#### Withdrawal Sites with DH Feature Base View

Agency Code | Site Number | Station Name | Facility Number | Admin Number | Site Type Code | Latitude | Longitude | Coordinate Accuracy | Coordinate Datum | Coordinate Method | District Code | State FIPS Code | County FIPS Code | Country Code | Hydrologic Unit Code | National Water Use Code | Primary Use of Site | Time Zone Code | Daylight Savings Time Flag
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
Global: Custom Text | DH Feature: HydroID - Unique Feature ID (When Base View is DH Feature) | DH Feature: Feature Name | (Bridge to dH Feature via dh_link_facility_mps) DH Feature: HydroID - Unique Feature ID | (Bridge to dH AdminReg Feature via dh_link_admin_fa_or with established facility link) DH AdminReg Feature: Dh adminreg feature ID | DH Feature: Bundle | Field: Geometry (Latitude Only) | Field: Geometry (Longitude Only) | Global: Custom Text (U for Unknown) | Global: Custom Text (WGS84)| Global: Custom Text (U for Unknown) | Overlay? | Will be same as district code |(Bridge to dH Feature via dh_link_facility_mps) dH Feature: Link Facility to usafips*** we will need to overlay for discharging sites however | Global: Custom Text (US) | Intersect with HUC Layer- HUC 8 at least. HUC 12 preferred | (Bridge to dH Feature via dh_link_facility_mps) DH Feature: ftype | Global: Custom Text (W for withdrawal or V for withdrawal/return)| Global: Custom Text (EST) | Global: Custom Text (Y)

#### Discharge Sites with DH TimeSeries Base View

Agency Code | Site Number | Station Name | Facility Number | Admin Number | Site Type Code | Latitude | Longitude | Coordinate Accuracy | Coordinate Datum | Coordinate Method | District Code | State FIPS Code | County FIPS Code | Country Code | Hydrologic Unit Code | National Water Use Code | Primary Use of Site | Time Zone Code | Daylight Savings Time Flag
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
Global: Custom Text | DH Feature: HydroID - Unique Feature ID (dH Timeseries LEFT OUTER JOIN to dh_feature-- named Outfall in VAHydro) | DH Feature: Feature Name (dH Timeseries LEFT OUTER JOIN to dh_feature)|  DH Feature: HydroID - Unique Feature ID (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps (relationship to outfall))| DH AdminReg Feature: Dh adminreg feature ID (need to figure out relationship)| DH Feature: ftype | Field: Geometry (Latitude Only) (dH Timeseries LEFT OUTER JOIN to dh_feature)| Field: Geometry (Longitude Only) (dH Timeseries LEFT OUTER JOIN to dh_feature) | Global: Custom Text (U for Unknown) | Global: Custom Text (WGS84)| Global: Custom Text (U for Unknown) | Overlay? | Will be same as district code | Overlay? | Global: Custom Text (US) | Intersect with HUC Layer- HUC 8 at least. HUC 12 preferred | DH Feature: ftype (Bridge to dH Feature via dh_link_facility_mps with relationship to outfall) | Global: Custom Text (V for withdrawal/return)| Global: Custom Text (EST) | Global: Custom Text (Y)


***

### Facility File 

Facility Number | Admin ID | Facility Name | Type of Facility | State | County | HUC Code | Water Use Category | Permitting Agency | Type of Permit | Permit Number 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|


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



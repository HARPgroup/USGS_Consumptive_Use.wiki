
## Required Files to Include in NWIS SWUDS Export

The tables below include the mapping used in VAHydro to obtain the required export information. 

### Google Doc Examples
+ [Examples from Katherine Paybins](https://docs.google.com/spreadsheets/d/17Y5LIiWG7udu9PFrVuGOKUJq1apJs4OtgO_RpAkXqok/edit?usp=sharing)

### Site Files
#### Withdrawal Sites (DH Feature Base View)

Agency Code | Site Number | DEQ Well Number |Station Name | Facility Number | Admin Number | Site Type Code | Latitude | Longitude | Coordinate Accuracy | Coordinate Datum | Coordinate Method | District Code | State FIPS Code | County FIPS Code | Country Code | Hydrologic Unit Code | Data Reliability Code | National Water Use Code | Primary Use of Site | Time Zone Code | Daylight Savings Time Flag
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
Global: Custom Text | DH Feature: HydroID - Unique Feature ID (When Base View is DH Feature) | DH Properties: propcode (Links a dH Properties entry to base table dh_feature) |DH Feature: Feature Name | (Bridge to dH Feature via dh_link_facility_mps) DH Feature: HydroID - Unique Feature ID | DH AdminReg Feature: Dh adminreg feature ID (A bridge to the dH AdminReg Feature entity that is referenced via dh_link_admin_location (Relationship with facility)) | DH Feature: Bundle | Field: Geometry (Latitude Only) | Field: Geometry (Longitude Only) | Global: Custom Text (U for Unknown) | Global: Custom Text (WGS84)| Global: Custom Text (U for Unknown) | Overlay? | Will be same as district code |(Bridge to dH Feature via dh_link_facility_mps) dH Feature: Link Facility to usafips*** we will need to overlay for discharging sites however | Global: Custom Text (US) | Global: Custom Text (U) | Intersect with HUC Layer- HUC 8 at least. HUC 12 preferred | (Bridge to dH Feature via dh_link_facility_mps) DH Feature: ftype | Global: Custom Text (W for withdrawal or V for withdrawal/return)| Global: Custom Text (EST) | Global: Custom Text (Y)
VA087 | 59680 |  | LAKE ANNA UNIT #2 | 702023 | 163209 | Surface Water Intake | 38.063056000000 | -77.790556000000 | U | WGS84 | U | | | | US | | U | nuclearpower | W | EST | Y | 

#### Discharge Sites (DH TimeSeries Base View)

Agency Code | Site Number | Station Name | Facility Number | Admin Number | Site Type Code | Latitude | Longitude | Coordinate Accuracy | Coordinate Datum | Coordinate Method | District Code | State FIPS Code | County FIPS Code | Country Code | Surface Waterbody Name | Hydrologic Unit Code | Data Reliability Code |National Water Use Code | Primary Use of Site | Time Zone Code | Daylight Savings Time Flag
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
Global: Custom Text | DH Feature: HydroID - Unique Feature ID (dH Timeseries LEFT OUTER JOIN to dh_feature-- named Outfall in VAHydro) | DH Feature: Feature Name (dH Timeseries LEFT OUTER JOIN to dh_feature)|  DH Feature: HydroID - Unique Feature ID (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps (relationship to outfall))| DH AdminReg Feature: Dh adminreg feature ID (A bridge to the dH AdminReg Feature entity that is referenced via dh_link_admin_location (Relationship with facility))| DH Feature: ftype | Field: Geometry (Latitude Only) (dH Timeseries LEFT OUTER JOIN to dh_feature)| Field: Geometry (Longitude Only) (dH Timeseries LEFT OUTER JOIN to dh_feature) | Global: Custom Text (U for Unknown) | Global: Custom Text (WGS84)| Global: Custom Text (U for Unknown) | Overlay? | Will be same as district code | Overlay? | Global: Custom Text (US) | DH Properties: propcode (dH Timeseries LEFT OUTER JOIN to dh_feature and filter for Waterbody Name GNIS) | Global: Custom Text (U) | Intersect with HUC Layer- HUC 8 at least. HUC 12 preferred | DH Feature: ftype (Bridge to dH Feature via dh_link_facility_mps with relationship to outfall) | Global: Custom Text (V for withdrawal/return)| Global: Custom Text (EST) | Global: Custom Text (Y)
VA087 | 443820 | FROM VA0000248 | 441049 | 439589 | outfall | 37.193611110988 | -80.540277778038 | U | WGS84 | U | | | | US | Stroubles Creek | |  U | industrial | V | EST | Y

***

### Facility Files
#### Withdrawing Facilities (DH Feature Base View)

Facility Number | Admin ID | Facility Name | Type of Facility | State | County | HUC Code | Permitting Agency | Type of Permit
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
DH Feature: HydroID (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps) | DH Adminreg Feature: Dh adminreg feature ID (A bridge to the dH AdminReg Feature entity that is referenced via dh_link_admin_fa_or with relationship to facility link) | DH Feature: Feature Name (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps) | DH Feature: ftype (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps) | overlay? | dH Feature: Link Facility to usafips (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps) | Overlay? | Global: Custom text (VA087) | 
72023 | 163209 | NORTH ANNA NUCLEAR POWER PLANT |  nuclearpower | VA | Louisa | | VA087 | 


#### Discharging Facilities (DH Feature Base View)

Facility Number | Admin ID | Facility Name | Type of Facility | State | County | HUC Code | Permitting Agency | Type of Permit
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
DH Feature: HydroID ((A bridge to the dH Feature entity that is referenced via dh_link_facility_mps (Through dH Timeseries LEFT OUTER JOIN to dh_feature))  | DH Adminreg Feature: Dh adminreg feature ID (A bridge to the dH AdminReg Feature entity that is referenced via dh_link_admin_location (Relationship with facility)) | DH Feature: Feature Name (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps (Through dH Timeseries LEFT OUTER JOIN to dh_feature)) | DH Feature: ftype (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps (Through dH Timeseries LEFT OUTER JOIN to dh_feature) ) | overlay? | overlay? | Overlay? | Global: Custom text (VA087) | DH Adminreg Feature: ftype (A bridge to the dH AdminReg Feature entity that is referenced via dh_link_admin_location (through Through dH Timeseries LEFT OUTER JOIN to dh_feature))
441049 | 439589 | US ARMY - RADFORD ARMY AMMUNITION PLANT | industrial | VA | | | VA087 | National Pollutant Discharge Elimination System (NPDES) Permit


***

### Annual and Monthly Water-Use Data

#### Withdrawals

From Agency Code | From Site Number | To Agency Code | To Site Number | Year | Data Source Code | Water Quantity Code | Water Type Code | Method Code | Accuracy Code | Data Aging Code| National Water Use Code| Preferred Flag|  Annual Value | Annual Reporting Unit Name | Monthly Reporting Unit Name | Water Quantity Comment | Jan Value | Feb Value | Apr Value | May Value | Jun Value | Jul Value | Aug Value | Sep Value | Oct Value | Nov Value | Dec Value 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
Global: Custom Text (VA087) | DH Feature: HydroID | Global: Custom Text (VA087) | DH Feature: HydroID (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps) | | Global: Custom Text (VA087) | DH Feature: Bundle | Global: Custom Text (WD)|Global: Custom Text (UNKN) | Global: Custom Text (N) | Global: Custom Text (W) | DH Feature: ftype (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps) | Global: Custom Text (Y) | | Global: Custom Text (MGal/yr) | Global: Custom Text (MGal/Month) | | | | | | | | | | | | | |

#### Discharges
From Agency Code | From Site Number | To Agency Code | To Site Number | Year | Data Source Code | Water Quantity Code | Water Type Code | Method Code | Accuracy Code | Data Aging Code| National Water Use Code| Preferred Flag|  Annual Value | Annual Reporting Unit Name | Monthly Reporting Unit Name | Water Quantity Comment | Jan Value | Feb Value | Apr Value | May Value | Jun Value | Jul Value | Aug Value | Sep Value | Oct Value | Nov Value | Dec Value 
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
Global: Custom Text (VA087) | DH Feature: HydroID (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps (relationship through dH Timeseries LEFT OUTER JOIN to dh_feature)) | Global: Custom Text (USEPA) | DH Feature: HydroID (dH Timeseries LEFT OUTER JOIN to dh_feature) | | Global: Custom Text (USEPA) | Global: Custom Text (RT) | Global: Custom Text (UN) | Global: Custom Text (UNKN) | Global: Custom Text (N) | Global: Custom Text (W) | DH Feature: ftype (A bridge to the dH Feature entity that is referenced via dh_link_facility_mps (with relationship with dH Timeseries LEFT OUTER JOIN to dh_feature)) | Global: Custom Text (Y) | | Global: Custom Text (MGal/yr) | Global: Custom Text (MGal/Month) | | | | | | | | | | | | | |

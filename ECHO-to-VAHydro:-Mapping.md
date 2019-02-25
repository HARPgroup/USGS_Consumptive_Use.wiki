[MAPPING DIAGRAMS FOR REFERENCE](https://github.com/connorb5/USGS_Consumptive_Use/wiki/ECHO----VAHydro-Mapping)

## 1. Import Permits:
### dH Adminreg Feature Mapping:
bundle | admincode | description | name | ftype | fstatus | startdate | enddate | permit_id | dh_link_admin_reg_issuer
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- 
permit | VA0002585 | National Pollutant Discharge Elimination System (NPDES) Permit | FCWA - LORTON WATER TREATMENT PLANT | npdes | active | 6/28/2012 | 6/27/2017 | VA0002585 | epa  

### Permit date Mapping:
ECHO | VAHydro
--- | ---
CWPEffectiveDate | startdate
ExpDate | enddate

### Permit fstatus Mapping:
ECHO (Status) | VAHydro (fstatus)
--- | ---
Effective | active
Terminated | revoked
Compliance Tracking Off | active
Admin Continued | active
Expired | expired
Effective; Compliance Tracking Partially Off | active
Terminated; Compliance Tracking Off | revoked
Not Needed | unknown
NA | unknown

_Let me know if any other ECHO statuses crop up!_


<br/><br/>

## 2. Import Facilities:
### Facility dH Feature Mapping:
bundle | name | ftype | hydrocode | fstatus | wkt_geom | address1 | city | dh_link_admin_location
--- | --- | --- | --- | --- | --- | --- | --- | ---
facility | FCWA - LORTON WATER TREATMENT PLANT | wwtp |  echo_VA0002585 | active | POINT (-77.256377 38.693388) | 9800 OX RD | LORTON | VA0002585

<br/><br/>

## 3. Import Facility Metadata:
### Facility dH Property Mapping:
1. **Last date permit was inspected on-site**

hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | --- | ---  | --- 
echo_VA0002585 | last_inspect | last_inspect |  |  |  | 6/28/2017 | 

2. **Logical combined sewer system value**

hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | --- | ---  | --- 
echo_VA0002585 | css | css |  |  | Yes |  | 

3. **Number of upstream outfalls**

hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | --- | ---  | --- 
echo_VA0002585 | cwp_cso_outfalls | cwp_cso_outfalls | 42 |  |  |  | 

4. **Receiving waterbody USGS name**

hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | --- | ---  | --- 
echo_VA0002585 | wb_gnis_name | wb_gnis_name |  |  | James River |  | 

5. **USGS reach code**

hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | --- | ---  | --- 
echo_VA0002585 | reachcode_rad | reachcode_rad |  |  | 02080203000393 |  | 

6. **Stressors that are causing impairment**

hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | --- | ---  | --- 
echo_VA0002585 | impair_cause | impair_cause |  | PATHOGENS |  |  | 

<br/><br/>

## 4. Import Release Points

* **_Release Points_**

bundle | name | ftype | hydrocode | fstatus | wkt_geom | dh_link_facility_mps
--- | --- | --- | --- | --- | --- | ---
transfer | TO DC0022004001 | release |  vahydro_DC0022004001 | active | POINT (38.81953 -77.04167) | echo_DC0022004

## 5. Import Outfalls:

* **_Outfalls_** (ftypes: outfall, outfall_ms4, outfall_internal, outfall_stormwater)

bundle | name | ftype | hydrocode | fstatus | wkt_geom | dh_link_facility_mps
--- | --- | --- | --- | --- | --- | ---
transfer | FROM DC0022004 | outfall |  echo_DC0022004001 | active | POINT (38.81953 -77.04167) | echo_DC0022004

## 5. Import Conveyances:

* **_Conveyances_**

bundle | name | ftype | hydrocode | fstatus | field_dh_from_entity | field_dh_to_entity
--- | --- | --- | --- | --- | --- | ---
conveyance | DC0022004 TO DC0022004001 | water_transfer |  vahydro_DC0022004_DC0022004001 | active |  vahydro_DC0022004001 |  echo_DC0022004001
* _Conveyance geom field populated in vahydro automatically from release and outfall geoms_ 

## 6. Import Outfall Timeseries Data:
### Outfall dH Timeseries Mapping:
1. **Discharge - Monthly Average Flow**

hydrocode | varkey | tsvalue | tstime | tsendtime | tscode
--- | ---  | ---  | --- | ---  | ---
echo_VA0002585008 | dmr_mon_mgd | 134 | 9/1/2015 | 9/30/2015 |  1

### Timeseries Mapping:
ECHO | VAHydro
--- | ---
DMRValueNmbr | tsvlaue
MonitoringPeriodEndDate - NmbrOfSubmission | tstime (the first of the month X number of months before MonitoringPeriodEndDate)
MonitoringPeriodEndDate | tsendtime

### NmbrOfSubmission:
Number of Months | Reporting Frequency
--- | ---
1 | monthly
2 | bi-monthly
3 | quarterly
4 | triannual
6 | semi-annual
12 | annual


## 7. Import Outfall Timeseries Flags as Properties:

1. **DMR Entry Exceeds Facility Design Flow**

featureid_dmr_flag_desflow | varkey | entity_type | propname | proptext | propcode
--- | --- | --- | --- | --- | --- | 
as.character(timeseries.dataframe_i$tid) | 'dmr_flag_desflow' | 'dh_timeseries' | 'dmr_flag_desflow' | 'Exceeds Facility Design Flow' | "dmr_flag_desflow"


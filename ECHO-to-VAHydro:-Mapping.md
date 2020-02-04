[MAPPING DIAGRAMS FOR REFERENCE](https://github.com/connorb5/USGS_Consumptive_Use/wiki/ECHO----VAHydro-Mapping)

## [ECHO CWA REST Services: Facility Search - Water:](https://echo.epa.gov/tools/web-services/facility-search-water)

Parameters that were queried in get_facilities REST service (stored in dataframe named _ECHO_Facilities_):

Parameter | qcolumn
| --- | --- |
"CWPName"| 1
"SourceID"| 2
"CWPStreet"| 3 
"CWPCity"|4 
"CWPState"|5
"CWPCounty"|10
"FacDerivedHuc"|14
"FacFIPSCode"|15
"CWPSICCodes"|21
"CWPNAICSCodes"|22
"FacLat"|23
"FacLong"|24
"CWPTotalDesignFlowNmbr"|25
"CWPActualAverageFlowNmbr"|26
"CWPFacilityTypeIndicator"|27
"CWPPermitStatusDesc"|61
"IssuingAgency"|62
"CWPPermitTypeDesc"|64
"CWPEffectiveDate"|66
"CWPExpirationDate"|68
"CWPStatus"|85
"CWPE90Cnt"|92
"CWPInspectionCount"|96
"CWPDateLastInspection"|98
"CWPCsoFlag"|205
"CWPCsoOutfalls"|206
"CWPStateWaterBodyCode"|207
"CWPStateWaterBodyName"|208
"RadGnisName"|210
"RadReachcode"|211
"AttainsStateCauses"|224

****

## 1. Import Agency:
### dH Agency Adminreg Feature
bundle | ftype | admincode
--- | --- | --- |
authority | federal_enviro_agency | epa

****

## 2. Import Permits:
### dH Adminreg Feature Mapping:
bundle | admincode | description | name | ftype | fstatus | startdate | enddate | permit_id | dh_link_admin_reg_issuer
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- 
permit | ECHO_Facilities$Facility.ID | ECHO_Facilities$CWPPermitTypeDesc | ECHO_Facilities$CWPName | ECHO_Facilities$CWPPermitTypeDesc | ECHO_Facilities$CWPPermitStatusDesc | ECHO_Facilities$CWPEffectiveDate | ECHO_Facilities$CWPExpirationDate | ECHO_Facilities$Facility.ID | agency.adminid (after importing agency feature)

### Permit date Mapping:
ECHO | VAHydro
--- | ---
CWPEffectiveDate | startdate
CWPExpirationDate | enddate

### Permit ftype:
ECHO | VAHydro
--- | --- |
National Pollutant Discharge Elimination System (NPDES) Permit | npdes_ip
General Permit Covered Facility | npdes_gp

### Permit fstatus Mapping:
ECHO (Status) | VAHydro (fstatus)
--- | ---
Effective | active
Admin Continued | active
Terminated | revoked
Expired | expired
Not Needed | unknown
NA | unknown
Denied | unknown
Pending | unknown


****

## 3. Import Facilities:
### Facility dH Feature Mapping:
bundle | name | ftype | hydrocode | fstatus | wkt_geom | address1 | city | dh_link_admin_location | dh_link_admin_fa_usafips
--- | --- | --- | --- | --- | --- | --- | --- | --- | ---
facility | ECHO_Facilities$CWPName | pattern recognition off of CWPName | paste0("echo_",ECHO_Facilities$Facility.ID) | ECHO_Facilities$CWPPermitStatusDesc | paste0('POINT (', ECHO_Facilities$FacLong, ' ', ECHO_Facilities$FacLat,')' | ECHO_Facilities$CWPStreet | ECHO_Facilities$CWPCity | permit.adminid$adminid[match(permit.adminid$admincode,facilities$dh_link_admin_location)] | 51107

****

## 4. Import Facility Metadata:
### Facility dH Property Mapping:
1. **Last date permit was inspected on-site**

bundle | entity_type | featureid | hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | ---  | --- | ---  | --- | ---  | --- 
'dh_properties' | 'dh_feature' | as.character(facility$hydroid) | paste0("echo_",ECHO_Facilities$Facility.ID) | last_inspect | last_inspect |  |  |  | ECHO_Facilities$CWPDateLastInspection | 

2. **Logical combined sewer system value**

bundle | entity_type | featureid | hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | ---  | --- | ---  | --- | ---  | --- 
'dh_properties' | 'dh_feature' | as.character(facility$hydroid) | paste0("echo_",ECHO_Facilities$Facility.ID) | css | css |  |  | ECHO_Facilities$CWPCsoFlag |  | 

3. **Number of upstream outfalls**

bundle | entity_type | featureid | hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | ---  | --- | ---  | --- | ---  | --- 
'dh_properties' | 'dh_feature' | as.character(facility$hydroid) | paste0("echo_",ECHO_Facilities$Facility.ID) | cwp_cso_outfalls | cwp_cso_outfalls | ECHO_Facilities$CWPCsoOutfalls |  |  |  | 

4. **Receiving waterbody USGS name**

bundle | entity_type | featureid | hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | ---  | --- | ---  | --- | ---  | --- 
'dh_properties' | 'dh_feature' | as.character(facility$hydroid) | paste0("echo_",ECHO_Facilities$Facility.ID) | wb_gnis_name | wb_gnis_name |  |  | ECHO_Facilities$RadGnisName |  | 

5. **USGS reach code**

bundle | entity_type | featureid | hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | ---  | --- | ---  | --- | ---  | --- 
'dh_properties' | 'dh_feature' | as.character(facility$hydroid) | paste0("echo_",ECHO_Facilities$Facility.ID) | reachcode_rad | reachcode_rad |  |  | ECHO_Facilities$RadReachcode |  | 

6. **Stressors that are causing impairment**

bundle | entity_type | featureid | hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | ---  | --- | ---  | --- | ---  | --- 
'dh_properties' | 'dh_feature' | as.character(facility$hydroid) | paste0("echo_",ECHO_Facilities$Facility.ID) | impair_cause | impair_cause |  | ECHO_Facilities$AttainsStateCauses |  |  | 

6. **Design Flow**

bundle | entity_type | featureid | hydrocode | varkey | propname | propvalue | proptext | propcode | startdate | enddate
--- | ---  | ---  | --- | ---  | ---  | --- | ---  | --- | ---  | --- 
'dh_properties' | 'dh_feature' | as.character(facility$hydroid) | paste0("echo_",ECHO_Facilities$Facility.ID) | design_flow | design_flow | ECHO_Facilities$DesignFlow_mgd |  |  |  | 

****

## 5. Import Release Points

Outfalls are found after using the ECHO EFF REST Services: Effluent Charts-Discharge Monitoring Reports, using the list of facilities generated from the ECHO Facility Search REST service.

* **_Release Points_**

bundle | name | ftype | hydrocode | fstatus | wkt_geom | dh_link_facility_mps
--- | --- | --- | --- | --- | --- | ---
transfer | paste0('TO ',ECHO_Outfalls$OutfallID) | release | paste0('vahydro_',ECHO_Outfalls$OutfallID) | ifelse(ECHO_Outfalls$OutfallID%in%gsub("echo_","", as.character(timeseries$hydrocode)),'active','inactive') | paste0('POINT (',long[i],' ',lat[i],')') | facility.hydroid$hydroid[match(releasepoint$dh_link_facility_mps,facility.hydroid$hydrocode)] (dependent on facility import)

wkt_geom generation (use outfall coordinates. If not available, use facility level coordinates):

`for (i in 1:length(releasepoint$bundle)){
  print(paste("Processing Release Point ",i," of ", length(releasepoint$hydrocode)))
  if(!is.na(ECHO_Facilities$FacLat[ECHO_Facilities$Facility.ID==ECHO_Outfalls$Facility.ID[i]]) & !is.na(ECHO_Facilities$FacLong[ECHO_Facilities$Facility.ID==ECHO_Outfalls$Facility.ID[i]])){
    releasepoint$dh_geofield[i]<-paste0('POINT (',ECHO_Facilities$FacLong[ECHO_Facilities$Facility.ID==ECHO_Outfalls$Facility.ID[i]],' ',ECHO_Facilities$FacLat[ECHO_Facilities$Facility.ID==ECHO_Outfalls$Facility.ID[i]],')')
  } else {
    lat<-ECHO_Outfalls$Latitude[ECHO_Outfalls$Facility.ID==ECHO_Outfalls$Facility.ID[i]]
    long<-ECHO_Outfalls$Longitude[ECHO_Outfalls$Facility.ID==ECHO_Outfalls$Facility.ID[i]]
    for (i in 1:length(lat)){
      if(!is.na(lat[i]) & !is.na(long[i])){
        releasepoint$dh_geofield[i]<-paste0('POINT (',long[i],' ',lat[i],')')
        break
      } else {
        releasepoint$dh_geofield[i]<-'NULL'
      }
    }
  }
} `

## 6. Import Outfalls:

* **_Outfalls_** (ftypes: outfall, outfall_ms4, outfall_internal, outfall_stormwater)

bundle | name | ftype | hydrocode | fstatus | wkt_geom | dh_link_facility_mps
--- | --- | --- | --- | --- | --- | ---
transfer | paste0('FROM ',ECHO_Outfalls$Facility.ID) | outfall |  paste0('echo_',ECHO_Outfalls$OutfallID) | ifelse(ECHO_Outfalls$OutfallID%in%gsub("echo_","", as.character(timeseries$hydrocode)),'active','inactive') | look below | facility.hydroid$hydroid[match(outfalls$dh_link_facility_mps,facility.hydroid$hydrocode)] (dependent on facility import)

wkt_geom generation:

`for (i in 1:length(outfalls$bundle)){
  print(paste("Processing Outfall ",i," of ", length(outfalls$hydrocode)))
  if(!is.na(ECHO_Outfalls$Latitude[ECHO_Outfalls$OutfallID==ECHO_Outfalls$OutfallID[i]]) & !is.na(ECHO_Outfalls$Longitude[ECHO_Outfalls$OutfallID==ECHO_Outfalls$OutfallID[i]])){
    outfalls$dh_geofield[i]<-paste0('POINT (',ECHO_Outfalls$Longitude[ECHO_Outfalls$OutfallID==ECHO_Outfalls$OutfallID[i]],' ',ECHO_Outfalls$Latitude[ECHO_Outfalls$OutfallID==ECHO_Outfalls$OutfallID[i]],')')  
  } else if (!is.na(ECHO_Facilities$FacLat[ECHO_Facilities$Facility.ID==ECHO_Outfalls$Facility.ID[i]]) & !is.na(ECHO_Facilities$FacLong[ECHO_Facilities$Facility.ID==ECHO_Outfalls$Facility.ID[i]])) {
    outfalls$dh_geofield[i]<-paste0('POINT (',ECHO_Facilities$FacLong[ECHO_Facilities$Facility.ID==ECHO_Outfalls$Facility.ID[i]],' ',ECHO_Facilities$FacLat[ECHO_Facilities$Facility.ID==ECHO_Outfalls$Facility.ID[i]])
  } else {
    outfalls$dh_geofield[i]<-'NULL'
  }
}`

## 6a. Import Outfall Properties

* **_Outfalls_** (propcodes: outfall, stormwater, cooling,internal,internal_sum)

**Stormwater**

bundle | featureid | entity_type | varkey | propname | propvalue| proptext | propcode
--- | --- | --- | --- | --- | --- | --- | ---
dh_properties | *hydroid of outfall* | dh_feature | vpdes_outfall_type | vpdes_outfall_type | | Outfall that tracks stormwater discharge through municipal separate storm sewer systems (MS4) | stormwater 

**Cooling**

bundle | featureid | entity_type | varkey | propname | propvalue| proptext | propcode
--- | --- | --- | --- | --- | --- | --- | ---
dh_properties | *hydroid of outfall* | dh_feature | vpdes_outfall_type | vpdes_outfall_type | | Power station cooling water outfall | cooling

**Internal**

bundle | featureid | entity_type | varkey | propname | propvalue| proptext | propcode
--- | --- | --- | --- | --- | --- | --- | ---
dh_properties | *hydroid of outfall* | dh_feature | vpdes_outfall_type | vpdes_outfall_type | | Outfall that monitors waste streams within a facility before being discharged. | internal

**Internal Sum**

bundle | featureid | entity_type | varkey | propname | propvalue| proptext | propcode
--- | --- | --- | --- | --- | --- | --- | ---
dh_properties | *hydroid of outfall* | dh_feature | vpdes_outfall_type | vpdes_outfall_type | | Outfall that monitors the cumulative waste streams within a facility before being discharged. | internal_sum

## 7. Import Conveyances:

* **_Conveyances_**

bundle | name | ftype | hydrocode | fstatus | field_dh_from_entity | field_dh_to_entity | dh_geofield
--- | --- | --- | --- | --- | --- | --- | ---
conveyance | paste0(ECHO_Outfalls$Facility.ID,' TO ',ECHO_Outfalls$OutfallID) | water_transfer |  paste0('vahydro_',ECHO_Outfalls$Facility.ID,'_',ECHO_Outfalls$OutfallID) | ifelse(ECHO_Outfalls$OutfallID%in%gsub("echo_","", as.character(timeseries$hydrocode)),'active','inactive') |  paste0('vahydro_',ECHO_Outfalls$OutfallID) |  paste0('echo_',ECHO_Outfalls$OutfallID) | paste('LINESTRING (',release.geofield,', ',outfall.geofield,')',sep="")

* _Conveyance geom field populated in vahydro automatically from release and outfall geoms_ 

## 8. Import Outfall Timeseries Data:

Using [ECHO EFF REST Services: Effluent Charts-Discharge Monitoring Reports](https://echo.epa.gov/tools/web-services/effluent-charts)

### Outfall dH Timeseries Mapping:
1. **Discharge - Monthly Average Flow**

hydrocode | varkey | tsvalue | tstime | tsendtime | tscode
--- | ---  | ---  | --- | ---  | ---
paste0('echo_',outfallID) | dmr_mon_mgd | dmr_value_nmbr | as.character(round_date(mdy(tsendtime_i[l]) %m-% months(tscode_i[l]),unit="month")) | monitoring_period_end_date |  nmbr_of_submission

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


## 9. Import Outfall Timeseries Flags as Properties:

1. **DMR Entry Exceeds Facility Design Flow**

featureid_dmr_flag_desflow | varkey | entity_type | propname | proptext | propcode
--- | --- | --- | --- | --- | --- | 
as.character(timeseries.dataframe_i$tid) | 'dmr_flag_desflow' | 'dh_timeseries' | 'dmr_flag_desflow' | 'Exceeds Facility Design Flow' | "dmr_flag_desflow"

2. **DMR Entry Exceeds 100*Median Outfall Discharge Value for Given Year**

featureid_dmr_flag_desflow | varkey | entity_type | propname | proptext | propcode
--- | --- | --- | --- | --- | --- | 
as.character(timeseries.dataframe_i$tid) | 'dmr_flag_units_100' | 'dh_timeseries' | 'dmr_flag_units_100' | "Exceeds 100*Median Outfall Discharge" | 'dmr_flag_units_100'

3. **DMR Entry Exceeds 1,000,000*Median Outfall Discharge Value for Given Year**

featureid_dmr_flag_desflow | varkey | entity_type | propname | proptext | propcode
--- | --- | --- | --- | --- | --- | 
as.character(timeseries.dataframe_i$tid) | 'dmr_flag_units_1000000' | 'dh_timeseries' | 'dmr_flag_units_1000000' | "Exceeds 1000000*Median Outfall Discharge" | 'dmr_flag_units_1000000'

4. **ECHO Flag**

featureid_dmr_flag_desflow | varkey | entity_type | propname | proptext | propcode
--- | --- | --- | --- | --- | --- | 
as.character(timeseries.dataframe_i$tid) | 'echo_flag' | 'dh_timeseries' | 'echo_flag' | look below | 'echo_flag'

* **_Typical ECHO Flags_**

propcode | proptext
--- | ---
E90 | Effluent Violation
D90 | DMR Overdue, with a numeric limit
D80 | DMR Overdue, monitoring only required

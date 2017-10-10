This code can be found within the repository, under code. Look for the R file with the same name. 

The purpose of this code is to download and format a list of all facilities and outfalls within Virginia. It queries ECHO to extract data between a certain date range and develop a list of state facilities. It then filters these facilities to those with reporting discharge data using ECHO's parameter codes. Finally, it uses each facility ID to find any outfalls at that facility with reporting discharge data and develops summary tables based on their flow rates and data availability.

Although the code itself is commented, the following blocks step through the more complicated components of the interface program:
Loop #1: Use the sourceIDs generated from the list of ECHO facilities to develop some basic summary statistics. Read the effluent data file for each facility and extract outfall feature numbers and monitoring dates. Can optionally filter for > discharge using the parameter code
>     for (i in 1:length(a$SourceID)) {
>       sourceID<-a$SourceID[i]
>       uri_effluent<-paste0("https://ofmpub.epa.gov/echo/eff_rest_services.download_effluent_chart?        
>     p_id=",sourceID,"&start_date=",startDate,"&end_date=",endDate)
>       b<-read.csv(uri_effluent,stringsAsFactors = F)
>       b<-b[b$parameter_code==50050,]
>       b$monitoring_period_end_date<-as.Date(as.POSIXct(b$monitoring_period_end_date,"EST",format='%m/%d/%Y'))
>       data_length[i]<-length(unique(b$monitoring_period_end_date))
>       if (data_length[i]>0){
>         date_min[i]<-min(b$monitoring_period_end_date)
>         date_max[i]<-max(b$monitoring_period_end_date)
>         outfalls[i]<-length(unique(b$perm_feature_nmbr))
>       }
>     }

Loop #2: Look into the effluent data from each individual outfall to confirm data is present in ECHO and to develop a list of feature identifiers that can be fed into ECHO or combined with facility ID to create a VPDES outfall number
>     for (i in 1:length(DMR_summary$SourceID)){
>       sourceID<-as.character(DMR_summary$SourceID[i])
>       uri_effluent<-paste0("https://ofmpub.epa.gov/echo/eff_rest_services.download_effluent_chart?    p_id=",sourceID,"&start_date=",startDate,"&end_date=",endDate)
>       b<-read.csv(uri_effluent,stringsAsFactors = F)
>       b<-b[b$parameter_code==50050,]
>       features<-unique(b$perm_feature_nmbr)
>       for (j in 1:length(features)){
>         if(!is.na(as.numeric(features[j]))){
>           addedzeroes<-paste(rep(0,3-nchar(features[j])),collapse = '')
>           features[j]<-paste0(addedzeroes,as.character(features[j]))
>         } else{
>           features[j]<-as.character(features[j])
>         }
>       }
>       VAID<-paste0(sourceID,features)
>       sourceID<-rep(sourceID,length(VAID))
>       feat_num<-c(feat_num,features)
>       VPDESID<-c(VPDESID,VAID)
>       ECHOID<-c(ECHOID,sourceID)
>     }

Loop #3: The most complicated loop in the code, loop 3 again uses the effluent data from every outfall generated in loop #2 to analyze mean discharge. It also investigates data availability, tracking which statistics each outfall measures and the permit limits set upon them by VPDES. A series of if-else statements are used to ensure data is properly being captured by taking the median limit value of the latest permit (in case of typos, R's "unique" command cannot identify a single limit alone).
`> for (i in 1:length(ECHOConv$feat_num)){`
`>   sourceID<-as.character(ECHOConv$ECHOID[i])`
`>   outfall<-as.character(ECHOConv$feat_num[i])`
`>   uri_effluent<-paste0("https://ofmpub.epa.gov/echo/eff_rest_services.download_effluent_chart?p_id=",sourceID,"&outfall=",outfall,"&start_date=",startDate,"&end_date=",endDate)`
`>   b<-read.csv(uri_effluent,stringsAsFactors = F)`
`>   b<-b[b$parameter_code==50050,]`
`>   codes<-unique(b$statistical_base_code)`
`>   Flowi<-numeric(length(codes))`
`>   Uniti<-numeric(length(codes))`
`>   Limiti<-numeric(length(codes))`
`>   Codedi<-unique(b$statistical_base_code)`
`>   for (j in 1:length(codes)){`
`>     Flowi[j]<-mean(b$dmr_value_nmbr[b$statistical_base_code==codes[j]],na.rm=T)`
`>     Uniti[j]<-unique(b$standard_unit_desc[b$statistical_base_code==codes[j]])`
`>     LimitswNA<-unique(b$limit_value_nmbr[b$statistical_base_code==codes[j]])`
`>     if(length(LimitswNA)>1){#Occasionally limits report as NA which can alter this code`
`>       if(length(LimitswNA[!is.na(LimitswNA)])>1){`
`>         warning("More than one real limit found, only using median")`
`>         Limiti[j]<-median(b$limit_value_nmbr[b$statistical_base_code==codes[j]&b$limit_end_date==max(b$limit_end_date[b$statistical_base_code==codes[j]],na.rm=T)],na.rm=T)`
`>       }else{`
`>       Limiti[j]<-LimitswNA[!is.na(LimitswNA)] `
`>       }`
`>     }else{`
`>       Limiti[j]<-LimitswNA`
`>     }`
`>     Codedi[j]<-unique(b$statistical_base_short_desc[b$statistical_base_code==codes[j]])`
`>   }`
`>   Flow<-c(Flow,Flowi)`
`>   Unit<-c(Unit,Uniti)`
`>   Limit<-c(Limit,Limiti)`
`>   Code<-c(Code,codes)`
`>   Coded<-c(Coded,Codedi)`
`>   feat_num<-c(feat_num,rep(outfall,length(codes)))`
`>   VPDESID<-c(VPDESID,rep(as.character(ECHOConv$VPDESID[i]),length(codes)))`
`>   ECHOID<-c(ECHOID,rep(sourceID,length(codes)))`
`> }`
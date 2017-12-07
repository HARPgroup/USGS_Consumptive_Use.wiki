This code can be found within the repository, under code. Look for the R file with the same name. 

The purpose of this code is to download and format a list of all facilities and outfalls within Virginia. It queries ECHO to extract data between a certain date range and develop a list of state facilities. It then filters these facilities to those with reporting discharge data using ECHO's parameter codes. Finally, it uses each facility ID to find any outfalls at that facility with reporting discharge data and develops summary tables based on their flow rates and data availability.

Although the code itself is commented, the following blocks step through the more complicated components of the interface program:
Block #1: Generate a list of facilities from ECHO using user-defined state/date range inputs. Basically, this first portion of the code will ping ECHOs databeses to download a list of all facilities with any sort of water pollutant permit. Outputs are formatted in XML from ECHO so this code calls the library 'XML' to handle that more readily
>     library(XML)
>     library(RCurl)
>     state<-"VA"
>     startDate<-"01/01/2016"
>     endDate<-"12/31/2016"
>     uri_query<-paste0("https://ofmpub.epa.gov/echo/cwa_rest_services.get_facilities?output=XML&p_st=",state,"&p_tribedist=0")
>     ECHO_xml<-getURL(uri_query)
>     ECHO_query<-xmlParse(ECHO_xml)
>     QID<-xmlToList(ECHO_query)
>     QID<-QID$QueryID
>     uri_summary<-paste0("https://ofmpub.epa.gov/echo/cwa_rest_services.get_download?output=CSV&qid=",QID)
>     a<-read.csv(uri_summary,stringsAsFactors = F)
>     rm(uri_summary,uri_query,ECHO_query,ECHO_xml,QID)

Block #2: The most complicated portion in the code, this loop generates a list of all outfalls from the facilities generated above and then finds every ECHO statistic related to them. The below code blocks help demonstrate this process. First, the code looks at given facility ID and downloads all data related to that faicility. It then formats outfall IDs in a manner congruent to that used in VPDES for all facilities with water related data (parameter code 50050).
>      for (i in 1:length(a$SourceID)) {
>        sourceID<-a$SourceID[i]
>        uri_effluent<-paste0("https://ofmpub.epa.gov/echo/eff_rest_services.download_effluent_chart?p_id=",sourceID,"&start_date=",startDate,"&end_date=",endDate)
>        b<-read.csv(uri_effluent,stringsAsFactors = F)
>        b<-b[b$parameter_code==50050,]
>        b$dmr_value_nmbr[b$nodi_code %in% c('C','7')]<-0
>        b$monitoring_period_end_date<-as.Date(as.POSIXct(b$monitoring_period_end_date,"EST",format='%m/%d/%Y'))
>        data_length<-length(unique(b$monitoring_period_end_date))
>        if (data_length>0){
>          featuresID<-unique(b$perm_feature_nmbr)
>          features<-unique(b$perm_feature_nmbr)
>          for (j in 1:length(features)){
>            if(!is.na(as.numeric(features[j]))){
>              addedzeroes<-paste(rep(0,3-nchar(features[j])),collapse = '')
>              features[j]<-paste0(addedzeroes,as.character(features[j]))
>            } else{
>              features[j]<-as.character(features[j])
>            }
>          }
Block #3: The most important part of the code, this continuation on the above loop (note lack of closure) to populate a self-expanding vector with the ID of all outfalls in ECHO as well as all the reported statistics for that outfall. It does this by looking at the data extracted above for a given facility and the list of formatted outfall IDs generated above. It then looks at all unique statistical code values one at a time, slowly adding limit, averaged statistic values, and the description of that code as it goes
>          for (k in 1:length(features)){
>            outfall<-as.character(features[k])
>            bspec<-b[b$perm_feature_nmbr==featuresID[k],]
>            codes<-unique(bspec$statistical_base_code)
>            Flowi<-numeric(length(codes))
>            Uniti<-numeric(length(codes))
>            Limiti<-numeric(length(codes))
>            Codedi<-unique(bspec$statistical_base_code)
>            for (j in 1:length(codes)){
>              Flowi[j]<-mean(bspec$dmr_value_nmbr[bspec$statistical_base_code==codes[j]],na.rm=T)
>              Uniti[j]<-unique(bspec$standard_unit_desc[bspec$statistical_base_code==codes[j]])
>              LimitswNA<-unique(bspec$limit_value_nmbr[bspec$statistical_base_code==codes[j]])
>              if(length(LimitswNA)>1){#Occasionally limits report as NA which can alter this code
>                if(length(LimitswNA[!is.na(LimitswNA)])>1){
>                  warning("More than one real limit found, only using median")
>                  Limiti[j]<-median(bspec$limit_value_nmbr[bspec$statistical_base_code==codes[j]&bspec$limit_end_date==max(bspec$limit_end_date[bspec$statistical_base_code==codes[j]],na.rm=T)],na.rm=T)
>                }else{
>                  Limiti[j]<-LimitswNA[!is.na(LimitswNA)] 
>                }
>              }else{
>                Limiti[j]<-LimitswNA
>              }
>              Codedi[j]<-unique(bspec$statistical_base_short_desc[bspec$statistical_base_code==codes[j]])
>            }
>            Flow<-c(Flow,Flowi)
>            Unit<-c(Unit,Uniti)
>            Limit<-c(Limit,Limiti)
>            Code<-c(Code,codes)
>            Coded<-c(Coded,Codedi)
>            feat_num<-c(feat_num,rep(outfall,length(codes)))
>            VPDESID<-c(VPDESID,paste0(sourceID,rep(outfall,length(codes))))
>            ECHOID<-c(ECHOID,rep(sourceID,length(codes)))
>          }
>        }else{
>          Flow<-c(Flow,NA)
>          Unit<-c(Unit,NA)
>          Limit<-c(Limit,NA)
>          Code<-c(Code,NA)
>          Coded<-c(Coded,NA)
>          feat_num<-c(feat_num,NA)
>          VPDESID<-c(VPDESID,NA)
>          ECHOID<-c(ECHOID,sourceID)
>        }
>      }
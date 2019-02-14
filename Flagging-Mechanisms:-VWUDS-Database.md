`VWUDS_2010_2017$vwuds_flag_coord<-`

`ifelse(VWUDS_2010_2017$Latitude>39.46601|`
                                          `VWUDS_2010_2017$Latitude<36.54076|
                                            VWUDS_2010_2017$Longitude<(-83.67539)|
                                            VWUDS_2010_2017$Longitude>(-75.16643)|
                                            is.na(VWUDS_2010_2017$Latitude)|
                                            is.na(VWUDS_2010_2017$Longitude),
                                          "vwuds_flag_coord","")`
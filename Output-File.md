The output file combines the transaction data from the input file with the location information from the GWR-GEO file. The input data is linked with the GWR-GEO data via object addresses. However, the output file no longer contains any addresses or other object identifiers. By default, a semicolon is used as the separator and “utf8” as the encoding.

The definition of the fields:
			
		
| Field                  | Type        | Description                               | Nomenclature                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Transaction date                          |
| Price                  | Number(,2)  | Final purchase price                       |
| ObjectType             | Nomenclature | Object type                                | 1=Single family house<br/> 2=Condominium                                                                        |
| SingleFamilyHouseType  | Nomenclature | Single family house type | Respondent specific categories (see [Configuration file](Configuration-file))|
| CondominiumType        | Nomenclature | Condominium type  | Respondent specific categories (see [Configuration file](Configuration-file))|
| PrimaryOrSecondary<br/>Home | Nomenclature | Usage: Primary or secondary home    | 1=Primary home<br/> 2=Secondary home                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenclature | Usage: Owner occupied or rented     | 1=Owner occupied<br/> 2=Rented                                                                                 |
| YearOfConstruction GWR| Nomenclature | Year of construction, category | 1=pre-1919<br/> 2= 1919 to 1945<br/> 3= 1946 to 1970<br/> 4= 1971 to 1990<br/> 5= 1991 to 2005<br/> 6= 2006 to 2015<br/> 7= >2015 |
| LandArea               | Number(6)   | Land area (for Single family houses) |
| VolumeOfBuilding       | Number(6)   | Volume of building (for Single family houses)          |
| StandardOfVolume| Nomenclature | Standard of volume | 1=GVA<br/>2=SIA416<br/>3=SIA116 
| NetLivingArea          | Number(6)   | Net living area (for Condominiums)     |
| NumberOfRooms          | Number(2,1)   | Number of rooms                             |
| NumberOfBathrooms      | Number(2)   | Number of bathrooms                         |
| NumberOfParkings       | Number(2)   | Number of parkings                         |
| ConstructionQuality    | Nomenclature | Construction quality   | Respondent specific categories (see [Configuration file](Configuration-file)) |
| PropertyCondition      | Nomenclature | Property condition    | Respondent specific categories (see [Configuration file](Configuration-file)) |
| Canton             	 | Nomenclature | Canton                         | 1=Zürich<br/> 2=Bern<br/> 3=Luzern<br/> 4=Uri<br/> 5=Schwyz<br/> 6=Obwalden<br/> 7=Nidwalden<br/> 8=Glarus<br/> 9=Zug<br/> 10=Fribourg<br/> 11=Solothurn<br/> 12=Basel-Stadt<br/> 13=Basel-Landschaft<br/> 14=Schaffhausen<br/> 15=Appenzell Ausserrhoden<br/> 16=Appenzell Innerrhoden<br/> 17=St. Gallen<br/> 18=Graubünden<br/> 19=Aargau<br/> 20=Thurgau<br/> 21=Ticino<br/> 22=Vaud<br/> 23=Valais<br/> 24=Neuchâtel<br/> 25=Genève<br/> 26=Jura |
| MajorStatisticalRegion | Nomenclature | Major statistical region               | 1=Région lémanique<br/> 2=Espace Mittelland<br/> 3=Nordwestschweiz<br/> 4=Zürich<br/> 5=Ostschweiz<br/> 6=Zentralschweiz<br/> 7=Ticino |
| CommunityType          | Nomenclature | Municipality type    | 1=Urban municipality of a large agglomeration<br/> 2=Urban municipality of a medium-sized agglomeration<br/> 3=Urban municipality of a small or outside agglomeration<br/> 4=Peri-urban municipality of high density<br/> 5=Peri-urban municipality of medium density<br/> 6=Peri-urban municipality of low density<br/> 7=Municipality of a rural centre<br/> 8=Centrally located rural municipality<br/> 9=Peripheral rural municipality |
| SecondAppartementQuota | Boolean     | Second appartements quota municipality (>20%) |  |
| TaxBurden              | Nomenclature | Tax burden pro municipality in % for a standard household | 1=low (0 to 5.1%)<br/>  2=moderate (>5.1 to 7.1%)<br/> 3=high (>7.1%) |
| TravelTimeToCenters    | Nomenclature | Travel time to centers (standardized average) | 1=short<br/> 2=moderate<br/> 3=long |
| PublicTransportQuality | Nomenclature | Public transport quality category  | 1=category A<br/> 2=category B<br/> 3=category C<br/> 4=category D<br/> 5=category E |
| NoiseExposure | Nomenclature | Aggregated noise exposure (in Decibel) | 1= 0 to 45dB<br/>  2= >45 to 52dB<br/> 3= >52dB |
| Slope          | Nomenclature | Slope | 1= 0 to 4 degrees<br/> 2= >4 to 9 degrees<br/> 3= >9 degrees|
| Exposure       | Nomenclature | Exposure (cardinal directions) | 1=North, northwest, east, northeast<br/> 2=West, southwest, south, southeast |
| LakeView       | Nomenclature | Visible lake area (in ha) | 1= 0ha<br/> 2= up to 100ha<br/> 3= >100ha |
| MountainView   | Nomenclature | Number visible mountain peaks | 1= 0 to 4 peaks<br/> 2= 5 to 13 peaks<br/> 3= >13 peaks |
| DistanceToLakes| Nomenclature | Distance to the nearest lake (in m) | 1= 0 to 100m<br/> 2= >100m |
| DistanceToRivers| Nomenclature | Distance to the nearest river (in m) | 1= 0 to 100m<br/> 2= >100m |
| DistanceToHighVoltage PowerLines| Nomenclature | Distance to the nearest high voltage power line (in m) | 1= 0 to 100m<br/> 2= >100m |
| ValidationFlags*	| Text	| The binary code indicates which validation rules have been breached for a particular transaction | |	
| MatchingType	| Nomenclature | Type of address matching |  0=Point Matching<br/> 1=Center street Matching Strassenmitte<br/> 2=Center community Matching PLZ<br/> 3 and 4=no Matching | 

*The ‘Validation Flags’ field indicates which validation rules have been breached for a specific transaction. The validation code corresponds to the sum of all x-th powers of 2, where x represents the respective number (see Validation) of the rule that has been breached. For example, the formula for the validation code when rules 1, 5 and 33 are violated is as follows: 2¹ + 2⁵ + 2³³ = 8589934626.

In addition to the Output file, the IMPI tool also generates a log file. This contains information about the quality of the matching (Matching type) and the validation of the input data. Furthermore, the respondent-specific nomenclatures from the [Configuration file](Configuration-file) are written to the log files.
The GWR-GEO file is a database file comprising four different tables. The ‘Buildings’ table is the main table and also forms the basis for the matching process. It contains the addresses of all relevant properties in Switzerland, together with the associated location variables. The addresses are taken from the Federal Register of Buildings and Dwellings (RBD = GWR in German). The location variables are derived from publicly available geodata sets. The FSO ensures that no combination of variables occurs fewer than three times in the ‘Buildings’ table (K-factor). The three tables ‘CenterStreets’, ‘CenterCommunities’ and ‘AlternativeZipcodes’ are auxiliary tables that are relevant solely for matching, but not for anonymisation.
<br/>
<br/>
The latest version of the GWR-GEO file can be downloaded from <https://github.com/bfs-preis/impi/releases>.
<br/>
<br/>
The definition of the fields in the Buildings table:
<br/>		
		
| Field                   | Type        | Description                   | Nomenclature                                                                   |
| :---- | :---- | :---- | :---- |
| EGID			 | Number(,0)  | Federal building identifier      |
| Street                 | String(200) | Street |
| StreetNumber           | String(10)  | Street number |
| ZipCode                | Number(4)   | Zip code      |
| Community              | String(200) | Municipality           |
| DesignationOfBuilding  | String(200) | Designation of building |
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
| YearOfConstruction GWR| Nomenclature | Year of construction, category | 1=pre-1919<br/> 2= 1919 to 1945<br/> 3= 1946 to 1970<br/> 4= 1971 to 1990<br/> 5= 1991 to 2005<br/> 6= 2006 to 2015<br/> 7= >2015 |

<br/>
The definition of the fields in the CenterStreets table:
<br/>
<br/>

| Field                   | Type        | Description                   | Nomenclature                                                                   |
| :---- | :---- | :---- | :---- |
| Street                 | String(200) | Street |
| ZipCode                | Number(4)   | Zip code           |
| Community              | String(200) | Municipality           |
| EGID			 | Number(,0)  | Federal building identifier      |

<br/>
The definition of the fields in the CenterCommunities table:
<br/>
<br/>

| Field                   | Type        | Description                   | Nomenclature                                                                        |
| :---- | :---- | :---- | :---- |
| ZipCode                | Number(4)   | Zip code           |
| Community              | String(200) | Municipality           |
| EGID			 | Number(,0)  | Federal building identifier      |

<br/>
The definition of the fields in the AlternativeZipcodes table:
<br/>
<br/>

| Field                   | Type        | Description                   | Nomenclature                                                                   |
| :---- | :---- | :---- | :---- |
| ZipCode original       | Number(4)   | Zip code           |
| ZipCode alternativ     | Number(4)   | Zip code           |


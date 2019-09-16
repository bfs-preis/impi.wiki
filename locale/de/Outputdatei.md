In der Outputdatei werden die Transaktionsdaten aus der Inputdatei und die Lageinformationen aus der GWR/GEO-Datei vereinigt. Die Anreicherung der Input- mit den GWR/GEO-Daten geschieht via Objektadresse. In der Outputdatei sind dann aber keine Adressen oder sonstigen Objektidentifikatoren mehr enthalten. Standardmässig wird ein Semikolon als Separator und 'utf8' als Encoding verwendet.

Die Definition der Felder:
			
		
| Feld                   | Type        | Beschreibung                              | Nomenklatur                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Transaktionsdatum                         |
| Price                  | Number(,2)  | Finaler Kaufpreis                         |
| ObjectType             | Nomenklatur | Objektart                                 | 1=Einfamilienhaus<br/> 2=Eigentumswohnung                                                                        |
| SingleFamilyHouseType  | Nomenklatur | Einfamilienhaus-Typ  | Bankenspezifische Kategorien (vgl. [Konfigurationsfile](Konfigurationsfile))  |
| CondominiumType        | Nomenklatur | Eigentumswohnungs-Typ | Bankenspezifische Kategorien (vgl. [Konfigurationsfile](Konfigurationsfile))  |
| PrimaryOrSecondary<br/>Home | Nomenklatur | Erst- bzw. Zweitwohnung          | 1=Erstwohnung<br/> 2=Zweitwohnung                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenklatur | selbstgenutzt bzw. vermietet     | 1=selbstgenutzt<br/> 2=vermietet                                                                                 |
| YearOfConstruction     | Nomenklatur | Baujahr               | 1=vor 1919<br/> 2=1919 bis 1945<br/> 3=1946 bis 1970<br/> 4=1971 bis 1990<br/> 5=1991 bis 2005<br/> 6=2006 bis 2015<br/> 7=nach 2015 |
| LandArea               | Number(6)   | Grundstückfläche (bei Einfamilienhäusern) |
| VolumeOfBuilding       | Number(6)   | Kubatur (bei Einfamilienhäusern)          |
| StandardOfVolume| Nomenklatur | Erfassungsart Kubatur| 1=GVA<br/>2=SIA416<br/>3=SIA116 
| NetLivingArea          | Number(6)   | Nettowohnfläche                           |
| NumberOfRooms          | Number(2,1)   | Anzahl Zimmer                             |
| NumberOfBathrooms      | Number(2)   | Anzahl Nasszellen                         |
| NumberOfParkings       | Number(2)   | Anzahl Parkplätze                         |
| ConstructionQuality    | Nomenklatur | Ausbaustandard                            | Bankenspezifische Kategorien (vgl. [Konfigurationsfile](Konfigurationsfile))  |
| PropertyCondition      | Nomenklatur | Gebäudezustand                            | Bankenspezifische Kategorien (vgl. [Konfigurationsfile](Konfigurationsfile))  |
| Canton             	 | Nomenklatur | Kanton                         | 1=Zürich<br/> 2=Bern<br/> 3=Luzern<br/> 4=Uri<br/> 5=Schwyz<br/> 6=Obwalden<br/> 7=Nidwalden<br/> 8=Glarus<br/> 9=Zug<br/> 10=Fribourg<br/> 11=Solothurn<br/> 12=Basel-Stadt<br/> 13=Basel-Landschaft<br/> 14=Schaffhausen<br/> 15=Appenzell Ausserrhoden<br/> 16=Appenzell Innerrhoden<br/> 17=St. Gallen<br/> 18=Graubünden<br/> 19=Aargau<br/> 20=Thurgau<br/> 21=Ticino<br/> 22=Vaud<br/> 23=Valais<br/> 24=Neuchâtel<br/> 25=Genève<br/> 26=Jura |
| MajorStatisticalRegion | Nomenklatur | Grossregionen               | 1=Région lémanique<br/> 2=Espace Mittelland<br/> 3=Nordwestschweiz<br/> 4=Zürich<br/> 5=Ostschweiz<br/> 6=Zentralschweiz<br/> 7=Ticino |
| CommunityType          | Nomenklatur | Gemeindetyp    | 1=Städtische Gemeinde einer grossen Agglomeration<br/> 2=Städtische Gemeinde einer mittelgrossen Agglomeration<br/> 3=Städtische Gemeinde einer kleinen oder ausserhalb einer Agglomeration<br/> 4=Periurbane Gemeinde hoher Dichte<br/> 5=Periurbane Gemeinde mittlerer Dichte<br/> 6=Periurbane Gemeinde geringer Dichte<br/> 7=Ländliche Zentrumsgemeinde<br/> 8=Ländliche Gemeinde nahe grosser Agglomerationen<br/> 9=Ländliche periphere Gemeinde |
| SecondAppartement<br/>Quota | Boolean     | Zweitwohnungsquote der Gemeinde (über 20%) |  |
| TaxBurden              | Nomenklatur | Steuerbelastung pro Gemeinde in % | 1=0 bis 5.4%<br/>  2=über 5.4 bis 6.8%<br/> 3=über 6.8% |
| TravelTimeToCenters    | Nomenklatur | Reisezeit zu Zentren in Minuten | 1=0 bis 11min<br/> 2=über 11 bis 18min<br/> 3=über 18min |
| PublicTransportQuality | Nomenklatur | ÖV-Güteklasse | 1=Klasse A<br/> 2=Klasse B<br/> 3=Klasse C<br/> 4=Klasse D<br/> 5=Klasse E |
| NoiseExposure | Nomenklatur | Aggregierte Lärmbelastung (in Dezibel) | 1=0 bis 45db<br/>  2=über 45 bis 52db<br/> 3=über 52db |
| Slope          | Nomenklatur | Hangneigung | 1=0 bis 4 Grad<br/> 2=über 4 bis 9 Grad<br/> 3=über 9 Grad|
| Exposure       | Nomenklatur | Exposition (Himmelsrichtungen) | 1=Nord, Nordwest, Ost, Nordost<br/> 2=West, Südwest, Süd, Südost |
| LakeView       | Nomenklatur | Sichtbare Seefläche (in ha) | 1=0ha<br/> 2=bis 100ha<br/> 3=über 100ha |
| MountainView   | Nomenklatur | Anzahl sichtbare Berggipfel | 1=0 bis 4 Gipfel<br/> 2=5 bis 13 Gipfel<br/> 3=über 13 Gipfel |
| DistanceToLakes| Nomenklatur | Distanz zum nächsten See in Meter | 1=0 bis 100m<br/> 2=über 100m |
| DistanceToRivers| Nomenklatur | Distanz zum nächsten Fluss in Meter | 1=0 bis 100m<br/> 2=über 100m |
| DistanceToHighVoltage<br/>PowerLines| Nomenklatur | Distanz zur nächsten Hochspannungsleitung in Meter | 1=0 bis 100m<br/> 2=über 100m |
|ValidationFlags*| Text     | Binärcode vermerkt, welche Validierungsregeln für eine bestimmte Transaktion verletzt wurden.| |
| MatchingType | Nomenklatur |   | 0=objektgenaues Matching<br/> 1=Matching Strassenmitte<br/> 2=Matching PLZ<br/> 3 und 4=kein Matching möglich|

*Im Feld «ValidationFlags» wird vermerkt, welche Validierungsregeln für eine bestimmte Transaktion verletzt wurden. Der Validierungscode entspricht der Summe aller x-ten Potenzen von 2. Wobei x für die jeweilige Nummer (vgl. [Validierung](Validierung)) der verletzten Regel steht. Die Formel für den Validierungscode bei einer Verletzung der Regeln 1, 5 und 33 sieht beispielsweise folgendermassen aus: 2<sup>1</sup> + 2<sup>5</sup> + 2<sup>33</sup> = 8589934626.
 
Neben dem Outputfile produziert das IMPI-Tool auch ein Logfile. Darin sind Informationen über die Qualität des Matchings (MatchingType) und die Validierung der Inputdaten enthalten. Zudem werden die bankenspezifischen Nomenklaturen aus dem Konfigfile in die Logfiles geschrieben.

Dans le fichier de sortie, les données du fichier d’entrée sont complétées par les informations de la localisation contenues dans le fichier RegBL/Géo. L’enrichissement des données d’entrée avec celles du RegBL/Géo se fait grâce à l’adresse de l’immeuble. Toutefois, dans le fichier de sortie qui en résulte, aucune adresse ni aucun autre identificateur de l’immeuble n’y apparaissent. Le point-virgule est utilisé comme séparateur et l’encodage est « utf8 ».

Définition des champs :

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Date de transaction                         |
| Price                  | Number(,2)  | Prix final achat                         |
| Street                 | String(200) | Rue                |
| StreetNumber           | String(10)  | Numéro de rue     |
| ZipCode                | Number(4)   | NPA               |
| Community              | String(200) | Lieu                |
| ObjectType             | Nomenclature | Type d'objet                                 | 1=maison unifamiliale<br/> 2=appartement                                                                        |
| SingleFamilyHouseType  | Nomenclature | Type de maison                              | 1=maison individuelle<br/> 2=maison jumelée<br/> 3=maison mitoyenne d'angle<br/> 4=maison mitoyenne qui ne bénéficie pas d'une situation d'angle;<br/> 5=maison en terrasse<br/> 6=autre            |
| CondominiumType        | Nomenclature | Type d'appartement                     | 1=appartement<br/> 2=appartement en attique<br/> 3=appartement avec jardin<br/> 4=loft<br/> 5=autre                                        |
| PrimaryOrSecondary<br/>Home | Nomenclature | Usage : résidence principale ou secondaire          | 1=résidence principale<br/> 2=résidence secondaire                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenclature | Usage : logement à usage propre ou offert en location     | 1=logement à usage propre<br/> 2=logement offert en location                                                                                 |
| YearOfConstruction     | Number(4)| Année de construction               | |
| LandArea               | Number(6)   | Superficie du terrain en m2 selon la norme SIA 416 (pour les maisons) |
| VolumeOfBuilding       | Number(6)   | Cubage en m3 selon la norme SIA 416 (pour les maisons)   |
| NetLivingArea          | Number(6)   | Surface nette habitable                        |
| NumberOfRooms          | Number(2,1)   | Nombre de pièces                         |
| NumberOfBathrooms      | Number(2)   | Nombre de salles de bains                  |
| NumberOfParkings       | Number(2)   | Nombre de places de stationnement          |
| ConstructionQuality    | Nomenclature | Qualité de la construction                | 1=faible<br/> 2=moyenne<br/> 3=bonne<br/> 4= très bonne                                                            |
| PropertyCondition      | Nomenclature | Etat du bâtiment                            | 1=mauvais<br/> 2=non-rénové<br/> 3=rénové<br/> 4=comme neuf                                                                 |
| Canton             	 |  Nomenclature | Canton                         | 1=Zürich<br/> 2=Bern<br/> 3=Luzern<br/> 4=Uri<br/> 5=Schwyz<br/> 6=Obwalden<br/> 7=Nidwalden<br/> 8=Glarus<br/> 9=Zug<br/> 10=Fribourg<br/> 11=Solothurn<br/> 12=Basel-Stadt<br/> 13=Basel-Landschaft<br/> 14=Schaffhausen<br/> 15=Appenzell Ausserrhoden<br/> 16=Appenzell Innerrhoden<br/> 17=St. Gallen<br/> 18=Graubünden<br/> 19=Aargau<br/> 20=Thurgau<br/> 21=Ticino<br/> 22=Vaud<br/> 23=Valais<br/> 24=Neuchâtel<br/> 25=Genève<br/> 26=Jura |
| MajorStatisticalRegion | Nomenklatur | Grande région               | 1=Région lémanique<br/> 2=Espace Mittelland<br/> 3=Suisse du Nord-Oues<br/> 4=Zürich<br/> 5=Suisse orientale<br/> 6=Suisse centrale<br/> 7=Ticino |
| CommunityType          | Nomenklatur | Gemeindetyp    | 1=Städtische Gemeinde einer grossen Agglomeration<br/> 2=Städtische Gemeinde einer mittelgrossen Agglomeration<br/> 3=Städtische Gemeinde einer kleinen oder ausserhalb einer Agglomeration<br/> 4=Periurbane Gemeinde hoher Dichte<br/> 5=Periurbane Gemeinde mittlerer Dichte<br/> 6=Periurbane Gemeinde geringer Dichte<br/> 7=Ländliche Zentrumsgemeinde<br/> 8=Ländliche Gemeinde nahe grosser Agglomerationen<br/> 9=Ländliche periphere Gemeinde |
| SecondAppartement<br/>Quota | Boolean     | Zweitwohnungsquote der Gemeinde (über 20%) |  |
| TaxBurden              | Nomenklatur | Steuerbelastung pro Gemeinde in % | 1=0 bis 5.4%<br/>  2=über 5.4 bis 6.8%<br/> 3=über 6.8% |
| TravelTimeToCenters    | Nomenklatur | Reisezeit zu Zentren in Minuten | 1=0 bis 11min<br/> 2=über 11 bis 18min<br/> 3=über 18min |
| PublicTransportQuality | Nomenklatur | ÖV-Güteklasse | 1=Klasse A<br/> 2=Klasse B<br/> 3=Klasse C<br/> 4=Klasse D<br/> 5=Klasse E |
| NoiseExposure | Nomenklatur | Aggregierte Lärmbelastung (in Dezibel) | 1=0 bis 45db<br/>  2=über 45 bis 52db<br/> 3=über 52db |
| Slope          | Nomenklatur | Hangneigung | 1=0 bis 4 Grad<br/> 2=über 4 bis 9 Grad<br/> 3über 9 Grad|
| Exposure       | Nomenklatur | Exposition (Himmelsrichtungen) | 1=Nord, Nordwest, Ost, Nordost<br/> 2=West, Südwest, Süd, Südost |
| LakeView       | Nomenklatur | Sichtbare Seefläche (in ha) | 1=0 bis 100ha<br/> 2=100 bis 600ha<br/> 3=über 600ha |
| MountainView   | Nomenklatur | Anzahl sichtbare Berggipfel | 1=0 bis 4 Gipfel<br/> 2=5 bis 13 Gipfel<br/> 3=über 13 Gipfel |
| DistanceToLakes| Nomenklatur | Distanz zum nächsten See in Meter | 1=0 bis 100m<br/> 2=über 100m |
| DistanceToRivers| Nomenklatur | Distanz zum nächsten Fluss in Meter | 1=0 bis 100m<br/> 2=über 100m |
| DistanceToHighVoltage<br/>PowerLines| Nomenklatur | Distanz zur nächsten Hochspannungsleitung in Meter | 1=0 bis 100m<br/> 2=über 100m |
|Fehlertyp Validierung| Text     | Binärcode vermerkt, welche Validierungsregeln für eine bestimmte Transaktion verletzt wurden.| |
| MatchingType | Nomenklatur |   | 0=objektgenaues Matching<br/> 1=Matching Strassenmitte<br/> 2=Matching PLZ<br/> 3 und 4=kein Matching möglich|


 



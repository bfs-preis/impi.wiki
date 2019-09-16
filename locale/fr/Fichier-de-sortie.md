Dans le fichier de sortie, les données du fichier d’entrée sont complétées par les informations de la localisation contenues dans le fichier RegBL/Géo. L’enrichissement des données d’entrée avec celles du RegBL/Géo se fait grâce à l’adresse de l’immeuble. Toutefois, dans le fichier de sortie qui en résulte, aucune adresse ni aucun autre identificateur de l’immeuble n’y apparaissent. Le point-virgule est utilisé comme séparateur et l’encodage est « utf8 ».

Définition des champs :

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Date de transaction                         |
| Price                  | Number(,2)  | Prix final achat                         |
| ObjectType             | Nomenclature | Type d'objet                                 | 1=maison unifamiliale<br/> 2=appartement                                                                        |
| SingleFamilyHouseType  | Nomenclature | Type de maison                              | Catégories spécifiques à l’institut de crédit (voir [Fichier de configuration](Fichier-de-configuration))|
| CondominiumType        | Nomenclature | Type d'appartement                     | Catégories spécifiques à l’institut de crédit (voir [Fichier de configuration](Fichier-de-configuration))|
| PrimaryOrSecondary<br/>Home | Nomenclature | Usage : résidence principale ou secondaire          | 1=résidence principale<br/> 2=résidence secondaire                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenclature | Usage : logement à usage propre ou offert en location     | 1=logement à usage propre<br/> 2=logement offert en location                                                                                 |
| YearOfConstruction     | Nomenclature| Année de construction               | 1=avant 1919<br/> 2=1919 à 1945<br/> 3=1946 à 1970<br/> 4=1971 à 1990<br/> 5=1991 à 2005<br/> 6=2006 à 2015<br/> 7=après 2015|
| LandArea               | Number(6)   | Superficie du terrain en m2 (pour les maisons) |
| VolumeOfBuilding       | Number(6)   | Cubage en m3 (pour les maisons)   |
| StandardOfVolume| Nomenclature | Type de saisie cubage| 1=GVA<br/>2=SIA416<br/>3=SIA116 
| NetLivingArea          | Number(6)   | Surface nette habitable                        |
| NumberOfRooms          | Number(2,1)   | Nombre de pièces                         |
| NumberOfBathrooms      | Number(2)   | Nombre de salles de bains                  |
| NumberOfParkings       | Number(2)   | Nombre de places de stationnement          |
| ConstructionQuality    | Nomenclature | Qualité de la construction                | Catégories spécifiques à l’institut de crédit (voir [Fichier de configuration](Fichier-de-configuration))|
| PropertyCondition      | Nomenclature | Etat du bâtiment                            | Catégories spécifiques à l’institut de crédit (voir [Fichier de configuration](Fichier-de-configuration))|
| Canton             	 |  Nomenclature | Canton                         | 1=Zürich<br/> 2=Bern<br/> 3=Luzern<br/> 4=Uri<br/> 5=Schwyz<br/> 6=Obwalden<br/> 7=Nidwalden<br/> 8=Glarus<br/> 9=Zug<br/> 10=Fribourg<br/> 11=Solothurn<br/> 12=Basel-Stadt<br/> 13=Basel-Landschaft<br/> 14=Schaffhausen<br/> 15=Appenzell Ausserrhoden<br/> 16=Appenzell Innerrhoden<br/> 17=St. Gallen<br/> 18=Graubünden<br/> 19=Aargau<br/> 20=Thurgau<br/> 21=Ticino<br/> 22=Vaud<br/> 23=Valais<br/> 24=Neuchâtel<br/> 25=Genève<br/> 26=Jura |
| MajorStatisticalRegion | Nomenclature | Grande région               | 1=Région lémanique<br/> 2=Espace Mittelland<br/> 3=Suisse du Nord-Oues<br/> 4=Zürich<br/> 5=Suisse orientale<br/> 6=Suisse centrale<br/> 7=Ticino |
| CommunityType          | Nomenclature | Type de commune    | 1=Commune urbaine d'une grande agglomération<br/> 2=Commune urbaine d'une agglomération moyenne<br/> 3=Commune urbaine d'une petite ou hors agglomération<br/> 4=Commune périurbaine de forte densité<br/> 5=Commune périurbaine de moyenne densité<br/> 6=Commune périurbaine de faible densité<br/> 7=Commune d'un centre rural<br/> 8=Commune rurale en situation centrale<br/> 9=Commune rurale périphérique |
| SecondAppartement<br/>Quota | Boolean     | Proportion de résidences secondaires (au dessus 20%) |  |
| TaxBurden              | Nomenclature | Charge fiscale par commune (en %) | 1=0 jusqu'à 5.4%<br/>  2=plus que 5.4 jusqu'à 6.8%<br/> 3=plus de 6.8% |
| TravelTimeToCenters    | Nomenclature | Temps de trajet aux centres (en minutes) | 1=0 jusqu'à 11min<br/> 2=plus que 11 jusqu'à 18min<br/> 3=plus que 18min |
| PublicTransportQuality | Nomenclature | Qualité de desserte par les transports publics | 1=Classe A<br/> 2=Classe B<br/> 3=Classe C<br/> 4=Classe D<br/> 5=Classe E |
| NoiseExposure | Nomenclature | Exposition au bruit (en décibels) | 1=0 jusqu'à 45db<br/>  2=plus que 45 jusqu'à 52db<br/> 3=plus que 52db |
| Slope          | Nomenclature | Déclivité du terrain | 1=0 jusqu'à 4 degrés<br/> 2=plus que 4 jusqu'à 9 degrés<br/> 3=plus que 9 degrés|
| Exposure       | Nomenclature | Exposition du terrain (selon les points cardinaux) | 1=nord, nord-ouest, est, nord-est<br/> 2=ouest, sud-ouest, sud, sud-est |
| LakeView       | Nomenclature | Surface visible des lacs (en hectares) | 1=0ha<br/> 2=plus que 0 jusqu'à 100ha<br/> 3=plus que 100ha |
| MountainView   | Nomenclature | Nombre de sommets visibles | 1=0 jusqu'à 4 sommets<br/> 2=5 jusqu'à 13 sommets<br/> 3=plus que 13 sommets |
| DistanceToLakes| Nomenclature | Distance jusqu'au lac le plus proche (en mètres) | 1=0 jusqu'à 100m<br/> 2=plus que 100m |
| DistanceToRivers| Nomenclature | Distance jusqu'au cours d'eau le plus proche (en mètres) | 1=0 jusqu'à 100m<br/> 2=plus que 100m |
| DistanceToHighVoltage<br/>PowerLines| Nomenclature | Distance jusqu'à la ligne à haute tension la plus proche (en mètres) | 1=0 jusqu'à 100m<br/> 2=plus que 100m |
|ValidationFlags*| Texte     | Le code indique quelles règles de validation ont été violées pour la transaction.| |
| MatchingType | Nomenclature |   | 0=Matching précis<br/> 1=Matching au milieu de la rue<br/> 2=Matching au centre du NPA<br/> 3 und 4=Matching pas possible|

*Le champ «ValidationFlags» indique quelles règles de validation ont été violées pour une transaction particulière. Le code de validation correspond à la somme de toutes les x-ièmes puissances de 2, où x représente le numéro correspondant (voir [Validation](Validation)) de la règle violée. La formule du code de validation pour une violation des règles 1, 5 et 33, par exemple, est la suivante : 2<sup>1</sup> + 2<sup>5</sup> + 2<sup>33</sup> = 8589934626.

Le logiciel IMPI produit en plus du fichier de sortie, également un fichier journal (log). Celui-ci contient les informations concernant la qualité de correspondance des adresses (MatchingType), de la validation des données d’entrée et les nomenclatures spécifiques des banques du fichier de configuration. 

 



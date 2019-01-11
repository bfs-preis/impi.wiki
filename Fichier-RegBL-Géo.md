Le fichier RegBL/Géo est un fichier base de données qui comprends quatre tables.
La table « Buildings » en est la table principale et représente la base pour les enrichissements. Il contient les adresses de tous les immeubles pertinents de Suisse et les variables de localisation correspondantes. Les adresses sont issues du Registre fédéral bâtiments et logements (RegBL). Les variables de localisation proviennent de sources publiques de données géolocalisées. L’OFS assure qu’aucune combinaison de variables n’apparaisse moins que trois fois dans la table « Buildings ». Pour les trois autres tables « CenterStreets », « CenterCommunities » et « AlternativeZipcodes », il s’agit de tables d’appui qui servent à lier les données mais pas à leur anonymisation.

Définition des champs de la table « Buildings » :
<br/>

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Date de transaction                         |
| Price                  | Number(,2)  | Prix final achat                         |
| ObjectType             | Nomenclature | Type d'objet                                 | 1=maison unifamiliale<br/> 2=appartement                                                                        |
| SingleFamilyHouseType  | Nomenclature | Type de maison                              | 1=maison individuelle<br/> 2=maison jumelée<br/> 3=maison mitoyenne d'angle<br/> 4=maison mitoyenne qui ne bénéficie pas d'une situation d'angle;<br/> 5=maison en terrasse<br/> 6=autre            |
| CondominiumType        | Nomenclature | Type d'appartement                     | 1=appartement<br/> 2=appartement en attique<br/> 3=appartement avec jardin<br/> 4=loft<br/> 5=autre                                        |
| PrimaryOrSecondary<br/>Home | Nomenclature | Usage : résidence principale ou secondaire          | 1=résidence principale<br/> 2=résidence secondaire                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenclature | Usage : logement à usage propre ou offert en location     | 1=logement à usage propre<br/> 2=logement offert en location                                                                                 |
| YearOfConstruction     | Nomenclature| Année de construction               | 1=avant 1919<br/> 2=1919 à 1945<br/> 3=1946 à 1970<br/> 4=1971 à 1990<br/> 5=1991 à 2005<br/> 6=2006 à 2015<br/> 7=après 2015|| LandArea               | Number(6)   | Superficie du terrain en m2 selon la norme SIA 416 (pour les maisons) |
| VolumeOfBuilding       | Number(6)   | Cubage en m3 selon la norme SIA 416 (pour les maisons)   |
| NetLivingArea          | Number(6)   | Surface nette habitable                        |
| NumberOfRooms          | Number(2,1)   | Nombre de pièces                         |
| NumberOfBathrooms      | Number(2)   | Nombre de salles de bains                  |
| NumberOfParkings       | Number(2)   | Nombre de places de stationnement          |
| ConstructionQuality    | Nomenclature | Qualité de la construction                | 1=faible<br/> 2=moyenne<br/> 3=bonne<br/> 4=très bonne                                                            |
| PropertyCondition      | Nomenclature | Etat du bâtiment                            | 1=mauvais<br/> 2=non-rénové<br/> 3=rénové<br/> 4=comme neuf                                                                 |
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
| LakeView       | Nomenclature | Surface visible des lacs (en hectares) | 1=0 jusqu'à 100ha<br/> 2=plus que 100 jusqu'à 600ha<br/> 3=plus que 600ha |
| MountainView   | Nomenclature | Nombre de sommets visibles | 1=0 jusqu'à 4 sommets<br/> 2=5 jusqu'à 13 sommets<br/> 3=plus que 13 sommets |
| DistanceToLakes| Nomenclature | Distance jusqu'au lac le plus proche (en mètres) | 1=0 jusqu'à 100m<br/> 2=plus que 100m |
| DistanceToRivers| Nomenclature | Distance jusqu'au cours d'eau le plus proche (en mètres) | 1=0 jusqu'à 100m<br/> 2=plus que 100m |
| DistanceToHighVoltage<br/>PowerLines| Nomenclature | Distance jusqu'à la ligne à haute tension la plus proche (en mètres) | 1=0 jusqu'à 100m<br/> 2=plus que 100m |

<br/>
Définition des champs de la table « CenterStreets »:
<br/>
<br/>

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :---- | :---- | :---- | :---- |
| Street                 | String(200) | Rue |
| ZipCode                | Number(4)   | NPA          |
| Community              | String(200) | Lieu           |
| EGID			 | Number(,0)  | Identificateur fédéral de bâtiment      |

<br/>
Définition des champs de la table « CenterCommunities »:
<br/>
<br/>

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :---- | :---- | :---- | :---- |
| ZipCode                | Number(4)   | NPA           |
| Community              | String(200) | Lieu           |
| EGID			 | Number(,0)  | Identificateur fédéral de bâtiment     |

<br/>
Définition des champs de la table « AlternativeZipcodes »:
<br/>
<br/>

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :---- | :---- | :---- | :---- |
| ZipCode original       | Number(4)   | NPA           |
| ZipCode alternativ     | Number(4)   | NPA          |







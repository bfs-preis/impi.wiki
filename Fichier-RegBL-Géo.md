Le fichier RegBL/Géo est un fichier base de données qui comprends quatre tables.
La table « Buildings » en est la table principale et représente la base pour les enrichissements. Il contient les adresses de tous les immeubles pertinents de Suisse et les variables de localisation correspondantes. Les adresses sont issues du Registre fédéral bâtiments et logements (RegBL). Les variables de localisation proviennent de sources publiques de données géolocalisées. L’OFS assure qu’aucune combinaison de variables n’apparaisse moins que trois fois dans la table « Buildings ». Pour les trois autres tables « CenterStreets », « CenterCommunities » et « AlternativeZipcodes », il s’agit de tables d’appui qui servent à lier les données mais pas à leur anonymisation.

Définition des champs de la table « Buildings » :

Définition des champs :

| Champs                   | Type        | Description                              | Nomenclature                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Date de transaction                         |
| Price                  | Number(,2)  | Prix final achat                         |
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



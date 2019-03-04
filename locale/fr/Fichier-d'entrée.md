Les fournisseurs de données saisissent les informations concernant les transactions immobilières du dernier trimestre dans le fichier d’entrée. Avec la date et le prix de la transaction, les informations concernant les caractéristiques physiques de l’immeuble (variables structurelles) et son utilisation sont aussi saisies. Le fichier d’entrée est en format csv. La configuration standard prévoit le point-virgule comme séparateur et « utf8 » pour l’encodage. La première ligne doit contenir les noms des champs.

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
| CondominiumType        | Nomenclature | Type d'appartement                     | 1=appartement à l'étage<br/> 2=appartement en attique<br/> 3=appartement avec jardin<br/> 4=loft<br/> 5=autre                                        |
| PrimaryOrSecondary<br/>Home | Nomenclature | Usage : résidence principale ou secondaire          | 1=résidence principale<br/> 2=résidence secondaire                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenclature | Usage : logement à usage propre ou offert en location     | 1=logement à usage propre<br/> 2=logement offert en location                                                                                 |
| YearOfConstruction     | Number(4)| Année de construction               | |
| LandArea               | Number(6)   | Superficie du terrain en m2 (pour les maisons) |
| VolumeOfBuilding       | Number(6)   | Cubage en m3 selon la norme SIA 416 (pour les maisons)   |
| StandardOfVolume| Nomenclature | Volumentstandard| 1=GVA<br/>2=SIA416<br/>3=SIA116 
| NetLivingArea          | Number(6)   | Surface nette habitable selon la norme SIA 416                       |
| NumberOfRooms          | Number(2,1)   | Nombre de pièces                         |
| NumberOfBathrooms      | Number(2)   | Nombre de salles de bains                  |
| NumberOfParkings       | Number(2)   | Nombre de places de stationnement          |
| ConstructionQuality    | Nomenclature | Qualité de la construction                | 1=faible<br/> 2=moyenne<br/> 3=bonne<br/> 4= très bonne                                                            |
| PropertyCondition      | Nomenclature | Etat du bâtiment                            | 1=mauvais<br/> 2=non-rénové<br/> 3=rénové<br/> 4=comme neuf                                                                 |


Nel file di input, il fornitore dei dati compila le informazioni sulle transazioni immobiliari del trimestre precedente. Oltre alla data e al prezzo della transazione sono incluse informazioni sulle proprietà fisiche (variabili strutturali) e sull'utilizzo degli immobili. Il file di input è un file csv. Per impostazione predefinita il punto e virgola è usato come separatore e “utf8” per la codifica. La prima riga deve essere composta dai nomi dei campi.
La definizione dei campi:

| Campo                    | Tipo        | Descrizione                              | Nomenclatura                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Data della transazione                      |
| Price                  | Number(,2)  | Prezzo di acquisto                         |
| Street                 | String(200) | Indirizzo (via)|
| StreetNumber           | String(10)  | Indirizzo (numero civico)     |
| ZipCode                | Number(4)   | Indirizzo (NPA)               |
| Community              | String(200) | Indirizzo (località)                |
| ObjectType             | Nomenclatura | Tipo di immobile                                 | 1=casa unifamiliare; <br/> 2=appartamento                                                                        |
| SingleFamilyHouseType  | Nomenclatura | Tipo di casa unifamiliare                              | 1=indipendente/isolata; <br/> 2=gemella; <br/> 3=a schiera: d'angolo;<br/> 4=a schiera: centrale;<br/> 5=terrazzata; <br/> 6=altro            |
| CondominiumType        | Nomenclatura | Tipo di appartamento                     | 1=appartamento ai piani; <br/> 2=attico; <br/> 3=pianterreno (con giardino);<br/> 4=loft; <br/> 5=altro                                        |
| PrimaryOrSecondary<br/>Home | Nomenclatura | Usage : résidence principale ou secondaire          | 1=résidence principale<br/> 2=résidence secondaire                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenclatura | Usage : logement à usage propre ou offert en location     | 1=logement à usage propre<br/> 2=logement offert en location                                                                                 |
| YearOfConstruction     | Number(4)| Année de construction               | |
| LandArea               | Number(6)   | Superficie du terrain en m2 selon la norme SIA 416 (pour les maisons) |
| VolumeOfBuilding       | Number(6)   | Cubage en m3 selon la norme SIA 416 (pour les maisons)   |
| NetLivingArea          | Number(6)   | Surface nette habitable                        |
| NumberOfRooms          | Number(2,1)   | Nombre de pièces                         |
| NumberOfBathrooms      | Number(2)   | Nombre de salles de bains                  |
| NumberOfParkings       | Number(2)   | Nombre de places de stationnement          |
| ConstructionQuality    | Nomenclature | Qualité de la construction                | 1=faible<br/> 2=moyenne<br/> 3=bonne<br/> 4= très bonne                                                            |
| PropertyCondition      | Nomenclature | Etat du bâtiment                            | 1=mauvais<br/> 2=non-rénové<br/> 3=rénové<br/> 4=comme neuf                                                                 |



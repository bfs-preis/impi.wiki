Nel file di input, il fornitore dei dati compila le informazioni sulle transazioni immobiliari del trimestre precedente. Oltre alla data e al prezzo della transazione sono incluse informazioni sulle proprietà fisiche (variabili strutturali) e sull'utilizzo degli immobili. Il file di input è un file csv. Per impostazione predefinita il punto e virgola è usato come separatore e “utf8” per la codifica. La prima riga deve essere composta dai nomi dei campi.<br/>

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
| SingleFamilyHouseType  | Nomenclatura | Tipo di casa unifamiliare | Categorie specifiche all’istituto di credito ([File di configurazione](File-di-configurazione)) |
| CondominiumType        | Nomenclatura | Tipo di appartamento   | Categorie specifiche all’istituto di credito ([File di configurazione](File-di-configurazione)) |
| PrimaryOrSecondary<br/>Home | Nomenclatura | Utilizzo: abitazione primaria o secondaria          | 1=abitazione primaria; <br/> 2=abitazione secondaria                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenclatura | Utilizzo: uso proprio o affitto     | 1=uso proprio; <br/> 2=affitto                                                                                  |
| YearOfConstruction     | Number(4)| Anno di costruzione                | |
| LandArea               | Number(6)   | Superficie del fondo m2 (case unifamiliari) |
| VolumeOfBuilding       | Number(6)   | Volume m3 (case unifamiliari)   |
| StandardOfVolume| Nomenclatura| Tipo di captazione volume| 1=GVA<br/>2=SIA416<br/>3=SIA116 
| NetLivingArea          | Number(6)   | Superficie abitabile netta m2                        |
| NumberOfRooms          | Number(2,1)   | Numero locali                         |
| NumberOfBathrooms      | Number(2)   | Numero bagni                  |
| NumberOfParkings       | Number(2)   | Numero posteggi          |
| ConstructionQuality    | Nomenclatura | Standard costruttivo    | Categorie specifiche all’istituto di credito ([File di configurazione](File-di-configurazione)) |
| PropertyCondition      | Nomenclatura | Stato dell'immobile     | Categorie specifiche all’istituto di credito ([File di configurazione](File-di-configurazione)) |



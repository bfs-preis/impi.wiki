In der Inputdatei erfasst der Berichterstatter Informationen zu den Immobilientransaktionen des vergangenen Quartals. Dazu gehören neben dem Transaktionsdatum und dem -preis auch Angaben zu den physischen Eigenschaften (Strukturvariablen) und der Nutzung der Objekte. Bei der Inputdatei handelt es sich um eine csv-Datei.
Standardmässig wird ein Semikolon als Separator und 'utf8' als Encoding verwendet. Die erste Zeile muss aus den Feldnamen bestehen.

Die Definition der Felder:
			
		
| Feld                   | Type        | Beschreibung                              | Nomenklatur                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Transaktionsdatum                         |
| Price                  | Number(,2)  | Finaler Kaufpreis                         |
| Street                 | String(200) | Strasse           |
| StreetNumber           | String(10)  | Strassennummer     |
| ZipCode                | Number(4)   | PLZ                |
| Community              | String(200) | Ort                |
| ObjectType             | Nomenklatur | Objektart                                 | 1=Einfamilienhaus<br/> 2=Eigentumswohnung                                                                        |
| SingleFamilyHouseType  | Nomenklatur | Einfamilienhaus-Typ                       | 1=Freistehend<br/> 2=Doppelhaushälfte<br/> 3=Reiheneckhaus<br/> 4=Reihenmittelhaus<br/> 5=Terrassenhaus<br/> 6=Andere            |
| CondominiumType        | Nomenklatur | Eigentumswohnungs-Typ                     | 1=Geschosswohnung<br/> 2=Attikawohnung<br/> 3=Gartenwohnung<br/> 4=Loft<br/> 5=Andere                                        |
| PrimaryOrSecondary<br/>Home | Nomenklatur | Nutzung: Erst- bzw. Zweitwohnung          | 1=Erstwohnung<br/> 2=Zweitwohnung                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenklatur | Nutzung: selbstgenutzt bzw. vermietet     | 1=selbstgenutzt<br/> 2=vermietet                                                                                 |
| YearOfConstruction     | Number(4)| Baujahr               | |
| LandArea               | Number(6)   | Grundstückfläche (bei Einfamilienhäusern) |
| VolumeOfBuilding       | Number(6)   | Kubatur (bei Einfamilienhäusern)          |
| StandardOfVolume| Nomenklatur | Erfassungsstandard Kubatur| 1=GVA<br/>2=SIA416<br/>3=SIA116 
| NetLivingArea          | Number(6)   | Nettowohnfläche                           |
| NumberOfRooms          | Number(2,1)   | Anzahl Zimmer                             |
| NumberOfBathrooms      | Number(2)   | Anzahl Nasszellen                         |
| NumberOfParkings       | Number(2)   | Anzahl Parkplätze                         |
| ConstructionQuality    | Nomenklatur | Ausbaustandard                            | 1=schlecht<br/> 2=durchschnittlich<br/> 3=gut<br/> 4=sehr gut                                                            |
| PropertyCondition      | Nomenklatur | Gebäudezustand                            | 1=schlecht<br/> 2=intakt<br/> 3=saniert<br/> 4=neuwertig                                                                 |

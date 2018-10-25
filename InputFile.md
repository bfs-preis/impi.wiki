# Spezifikation Input Datei

Die Input Datei ist eine CSV Datei.
Standartmässig wird ein ';' als Separator und 'utf8' als Encoding verwendet.
Die erste Zeile muss aus den Feldnamen bestehen.

Die Definition der Felder:
			
		
| Feld                   | Type        | Beschreibung                              | Nomenklatur                                                                                                  |
| ---------------------- | ----------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| TransactionDate        | String (DD.MM.YYYY)        | Transaktionsdatum                         |
| Price                  | Number(,2)  | Finaler Kaufpreis                         |
| Street                 | String(200) | Objekt-Identifikator (Strasse)            |
| StreetNumber           | String(10)  | Objekt-Identifikator (Strassennummer)     |
| ZipCode                | Number(4)   | Objekt-Identifikator (PLZ)                |
| Community              | String(200) | Objekt-Identifikator (Ort)                |
| ObjectType             | Nomenklatur | Objektart                                 | 1=Einfamilienhaus; 2=Eigentumswohnung                                                                        |
| SingleFamilyHouseType  | Nomenklatur | Einfamilienhaus-Typ                       | 1=Freistehend; 2=Doppelhaushälfte; 3=Reiheneckhaus; 4=Reihenmittelhaus; 5=Terrassenhaus; 6=Andere            |
| CondominiumType        | Nomenklatur | Eigentumswohnungs-Typ                     | 1=Geschosswohnung; 2=Attikawohnung; 3=Gartenwohnung; 4=Loft; 5=Andere                                        |
| PrimaryOrSecondaryHome | Nomenklatur | Nutzung: Erst- bzw. Zweitwohnung          | 1=Erstwohnung; 2=Zweitwohnung                                                                                |
| OwnerOccupiedOrRented  | Nomenklatur | Nutzung: selbstgenutzt bzw. vermietet     | 1=selbstgenutzt; 2=vermietet                                                                                 |
| YearOfConstruction     | Nomenklatur | Baujahr (kategorisiert)                   | 1=vor 1919; 2=1919 bis 1945; 3=1946 bis 1970; 4=1971 bis 1990; 5=1991 bis 2005; 6=2006 bis 2015; 7=nach 2015 |
| LandArea               | Number(6)   | Grundstückfläche (bei Einfamilienhäusern) |
| VolumeOfBuilding       | Number(6)   | Kubatur (bei Einfamilienhäusern)          |
| NetLivingArea          | Number(6)   | Nettowohnfläche                           |
| NumberOfRooms          | Number(2)   | Anzahl Zimmer                             |
| NumberOfBathrooms      | Number(2)   | Anzahl Nasszellen                         |
| NumberOfParkings       | Number(2)   | Anzahl Parkplätze                         |
| ConstructionQuality    | Nomenklatur | Ausbaustandard                            | 1=schlecht; 2=durchschnittlich; 3=gut; 4=sehr gut                                                            |
| PropertyCondition      | Nomenklatur | Gebäudezustand                            | 1=schlecht; 2=intakt; 3=saniert; 4=neuwertig                                                                 |

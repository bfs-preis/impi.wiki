In der Inputdatei erfasst der Berichterstatter Informationen zu den Immobilientransaktionen des vergangenen Quartals. Dazu gehören neben dem Transaktionsdatum und dem -preis auch Angaben zu den physischen Eigenschaften (Strukturvariablen) und der Nutzung der Objekte. Bei der Inputdatei handelt es sich um eine csv-Datei.
Standardmässig wird ein Semikolon als Separator und 'windows1252' als Encoding verwendet. Die erste Zeile muss aus den Feldnamen bestehen.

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
| SingleFamilyHouseType  | Nomenklatur | Einfamilienhaus-Typ    | Bankenspezifische Kategorien (vgl. [Konfigurationsfile](Konfigurationsfile))|
| CondominiumType        | Nomenklatur | Eigentumswohnungs-Typ  | Bankenspezifische Kategorien (vgl. [Konfigurationsfile](Konfigurationsfile))|
| PrimaryOrSecondary<br/>Home | Nomenklatur | Nutzung: Erst- bzw. Zweitwohnung          | 1=Erstwohnung<br/> 2=Zweitwohnung                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenklatur | Nutzung: selbstgenutzt bzw. vermietet     | 1=selbstgenutzt<br/> 2=vermietet                                                                                 |
| YearOfConstruction     | Number(4)| Baujahr               | |
| LandArea               | Number(6)   | Grundstückfläche (bei Einfamilienhäusern) |
| VolumeOfBuilding       | Number(6)   | Kubatur (bei Einfamilienhäusern)          |
| StandardOfVolume| Nomenklatur | Erfassungsart Kubatur| 1=GVA<br/>2=SIA416<br/>3=SIA116 
| NetLivingArea          | Number(6)   | Nettowohnfläche                           |
| NumberOfRooms          | Number(2,1)   | Anzahl Zimmer                             |
| NumberOfBathrooms      | Number(2)   | Anzahl Nasszellen                         |
| NumberOfParkings       | Number(2)   | Anzahl Parkplätze                         |
| ConstructionQuality    | Nomenklatur | Ausbaustandard    | Bankenspezifische Kategorien (vgl. [Konfigurationsfile](Konfigurationsfile)) |
| PropertyCondition      | Nomenklatur | Gebäudezustand    | Bankenspezifische Kategorien (vgl. [Konfigurationsfile](Konfigurationsfile)) |

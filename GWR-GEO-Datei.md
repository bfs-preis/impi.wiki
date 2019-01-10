Die GWR/GEO-Datei ist ein Datenbankfile, welches vier verschiedene Tabellen umfasst. Wobei die Tabelle "Buildings" die Haupttabelle ist, die auch die Grundlage für das Matching darstellt. Darin sind die Adressen sämtlicher relevanter Immobilien in der Schweiz samt der dazugehörigen Lagevariablen enthalten. Die Adressen kommen aus dem Eidgenössischen Gebäude- und Wohnungsregister (GWR). Die Lagevariablen stammen aus öffentlich zugänglichen Geodatensätzen. Das BFS stellt sicher, dass in der Tabelle Buildings keine Kombination der Variablen weniger als drei Mal vorkommt. Bei den drei Tabellen "CenterStreets", "CenterCommunities" und "AlternativeZipcodes" handelt es sich um Hilfstabellen, die einzig für das Matching aber nicht für die Anonymisierung von Bedeutung sind. 

Die Definition der Felder in der Tabelle Buildings:
			
		
| Feld                   | Type        | Beschreibung                   | Nomenklatur                                                                   |
| :---- | :---- | :---- | :---- |
| EGID			 | Number(,0)  | Eidgenössischer Gebäudeidentifikator      |
| Street                 | String(200) | Objekt-Identifikator (Strasse) |
| StreetNumber           | String(10)  | Objekt-Identifikator<br/> (Strassennummer)|
| ZipCode                | Number(4)   | Objekt-Identifikator<br/> (PLZ)           |
| Community              | String(200) | Objekt-Identifikator<br/> (Ort)           |
| Canton             	 | Nomenklatur | Kanton                         | 1=Zürich<br/> 2=Bern<br/> 3=Luzern<br/> 4=Uri<br/> 5=Schwyz<br/> 6=Obwalden<br/> 7=Nidwalden<br/> 8=Glarus<br/> 9=Zug<br/> 10=Fribourg<br/> 11=Solothurn<br/> 12=Basel-Stadt<br/> 13=Basel-Landschaft<br/> 14=Schaffhausen<br/> 15=Appenzell Ausserrhoden<br/> 16=Appenzell Innerrhoden<br/> 17=St. Gallen<br/> 18=Graubünden<br/> 19=Aargau<br/> 20=Thurgau<br/> 21=Ticino<br/> 22=Vaud<br/> 23=Valais<br/> 24=Neuchâtel<br/> 25=Genève<br/> 26=Jura |
| MajorStatisticalRegion | Nomenklatur | Grossregionen               | 1=Région lémanique<br/> 2=Espace Mittelland<br/> 3=Nordwestschweiz<br/> 4=Zürich<br/> 5=Ostschweiz<br/> 6=Zentralschweiz<br/> 7=Ticino |
| CommunityType          | Nomenklatur | Gemeindetyp    | 1=Städtische Gemeinde einer grossen Agglomeration<br/> 2=Städtische Gemeinde einer mittelgrossen Agglomeration<br/> 3=Städtische Gemeinde einer kleinen oder ausserhalb einer Agglomeration<br/> 4=Periurbane Gemeinde hoher Dichte<br/> 5=Periurbane Gemeinde mittlerer Dichte<br/> 6=Periurbane Gemeinde geringer Dichte<br/> 7=Ländliche Zentrumsgemeinde<br/> 8=Ländliche Gemeinde nahe grosser Agglomerationen<br/> 9=Ländliche periphere Gemeinde |
| SecondAppartement Quota | Boolean     | Zweitwohnungsquote der Gemeinde (über 20%) |  |
| TaxBurden              | Nomenklatur | Steuerbelastung pro Gemeinde in % | 1=0 bis 5.4%<br/>  2=über 5.4 bis 6.8%<br/> 3=über 6.8% |
| TravelTimeToCenters    | Nomenklatur | Reisezeit zu Zentren in Minuten | 1=0 bis 11min<br/> 2=über 11 bis 18min<br/> 3=über 18min |
| PublicTransportQuality | Nomenklatur | ÖV-Güteklasse | 1=Klasse A<br/> 2=Klasse B<br/> 3=Klasse C<br/> 4=Klasse D<br/> 5=Klasse E |
| NoiseExposure | Nomenklatur | Aggregierte Lärmbelastung (in Dezibel) | 1=0 bis 45db<br/>  2=über 45 bis 52db<br/> 3=über 52db |
| Slope          | Nomenklatur | Hangneigung | 1=0 bis 4 Grad<br/> 2=über 4 bis 9 Grad<br/> 3=über 9 Grad|
| Exposure       | Nomenklatur | Exposition (Himmelsrichtungen) | 1=Nord, Nordwest, Ost, Nordost<br/> 2=West, Südwest, Süd, Südost |
| LakeView       | Nomenklatur | Sichtbare Seefläche (in ha) | 1=0 bis 100ha<br/> 2=über 100 bis 600ha<br/> 3=über 600ha |
| MountainView   | Nomenklatur | Anzahl sichtbare Berggipfel | 1=0 bis 4 Gipfel<br/> 2=5 bis 13 Gipfel<br/> 3=über 13 Gipfel |
| DistanceToLakes| Nomenklatur | Distanz zum nächsten See in Meter | 1=0 bis 100m<br/> 2=über 100m |
| DistanceToRivers| Nomenklatur | Distanz zum nächsten Fluss in Meter | 1=0 bis 100m<br/> 2=über 100m |
| DistanceToHighVoltage PowerLines| Nomenklatur | Distanz zur nächsten Hochspannungsleitung in Meter | 1=0 bis 100m<br/> 2=über 100m |
| YearOfConstruction GWR| Nomenklatur |Kategorisiertes Baujahr aus dem GWR. Wird nicht in das Outputfile geschrieben | 1=vor 1919<br/> 2=1919 bis 1945<br/> 3=1946 bis 1970<br/> 4=1971 bis 1990<br/> 5=1991 bis 2005<br/> 6=2006 bis 2015<br/> 7=nach 2015 |

[BR]
Die Definition der Felder in der Tabelle CenterStreets:

| Feld                   | Type        | Beschreibung                   | Nomenklatur                                                                   |
| :---- | :---- | :---- | :---- |
| Street                 | String(200) | Objekt-Identifikator (Strasse) |
| ZipCode                | Number(4)   | Objekt-Identifikator<br/> (PLZ)           |
| Community              | String(200) | Objekt-Identifikator<br/> (Ort)           |
| EGID			 | Number(,0)  | Eidgenössischer Gebäudeidentifikator      |


Die Definition der Felder in der Tabelle CenterCommunities:

| Feld                   | Type        | Beschreibung                   | Nomenklatur                                                                        |
| :---- | :---- | :---- | :---- |
| ZipCode                | Number(4)   | Objekt-Identifikator<br/> (PLZ)           |
| Community              | String(200) | Objekt-Identifikator<br/> (Ort)           |
| EGID			 | Number(,0)  | Eidgenössischer Gebäudeidentifikator      |


Die Definition der Felder in der Tabelle AlternativeZipcodes:

| Feld                   | Type        | Beschreibung                   | Nomenklatur                                                                   |
| :---- | :---- | :---- | :---- |
| ZipCode original       | Number(4)   | Objekt-Identifikator<br/> (PLZ)           |
| ZipCode alternativ     | Number(4)   | Objekt-Identifikator<br/> (PLZ)           |










 








 








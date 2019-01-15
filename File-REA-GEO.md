Il file REA/GEO è un file in formato database che contiene quattro diverse tabelle. La tabella "Buildings" è la principale ed è anche la base per l’arricchimento dei dati. Vi sono inclusi gli indirizzi di tutti gli immobili rilevanti in Svizzera e le corrispondenti variabili di localizzazione. Gli indirizzi provengono dal Registro federale degli edifici e delle abitazioni (REA). Le variabili di localizzazione provengono da collezioni pubbliche di geodati. L’UST assicura che nessuna combinazione di variabili si verifichi meno di tre volte nella tabella Buildings. Le tre tabelle "CenterStreets", "CenterCommunities" e "AlternativeZipcodes" sono tabelle ausiliarie, rilevanti solo per il collegamento e non per l'anonimizzazione dei dati.
La definizione dei campi nella tabella Buildings:
<br/>

| Campo                    | Tipo        | Descrizione                              | Nomenclatura                                                                                                  |
| :--- | :--- | :--- | :--- |
| EGID			 | Number(,0)  | Identificatore federale dell’edificio      |
| Street                 | String(200) | Via |
| StreetNumber           | String(10)  | Numero civico|
| ZipCode                | Number(4)   | NPA           |
| Community              | String(200) | Località           |
| Canton             	 | Nomenclatura | Cantone                         | 1=Zurigo;<br/> 2=Berna;<br/> 3=Lucerna;<br/> 4=Uri;<br/> 5=Svitto;<br/> 6=Obvaldo;<br/> 7=Nidvaldo;<br/> 8=Glarona;<br/> 9=Zugo;<br/> 10=Friborgo;<br/> 11=Soletta;<br/> 12=Basilea città;<br/> 13=Basilea campagna;<br/> 14=Sciaffusa;<br/> 15=Appenzello esterno;<br/> 16=Appenzello interno;<br/> 17=S. Gallo;<br/> 18=Grigioni;<br/> 19=Argovia;<br/> 20=Tutgovia;<br/> 21=Ticino;<br/> 22=Vaud;<br/> 23=Vallese;<br/> 24=Neuchâtel;<br/> 25=Ginevra;<br/> 26=Giura |
| MajorStatisticalRegion | Nomenclatura | Grande regione               | 1=Regione del Lemano;<br/> 2=Espace Mittelland;<br/> 3=Svizzera nordoccidentale;<br/> 4=Zurigo;<br/> 5=Svizzera orientale;<br/> 6=Svizzera centrale;<br/> 7=Ticino<br/> |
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







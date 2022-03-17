Il file REA/GEO è un file in formato database che contiene quattro diverse tabelle. La tabella "Buildings" è la principale ed è anche la base per l’arricchimento dei dati. Vi sono inclusi gli indirizzi di tutti gli immobili rilevanti in Svizzera e le corrispondenti variabili di localizzazione. Gli indirizzi provengono dal Registro federale degli edifici e delle abitazioni (REA). Le variabili di localizzazione provengono da collezioni pubbliche di geodati. L’UST assicura che nessuna combinazione di variabili si verifichi meno di tre volte nella tabella Buildings (Fattore K). Le tre tabelle "CenterStreets", "CenterCommunities" e "AlternativeZipcodes" sono tabelle ausiliarie, rilevanti solo per il collegamento e non per l'anonimizzazione dei dati.<br/>

È possibile scaricare la versione attuale del file REA/GEO all'indirizzo: https://github.com/bfs-preis/impi/releases . 

La definizione dei campi nella tabella Buildings:
<br/>

| Campo                    | Tipo        | Descrizione                              | Nomenclatura                                                                                                  |
| :--- | :--- | :--- | :--- |
| EGID			 | Number(,0)  | Identificatore federale dell’edificio      |
| Street                 | String(200) | Via |
| StreetNumber           | String(10)  | Numero civico|
| ZipCode                | Number(4)   | NPA           |
| Community              | String(200) | Località           |
| DesignationOfBuilding  | String(200) | Designazione dell’edificio |
| Canton             	 | Nomenclatura | Cantone                         | 1=Zurigo;<br/> 2=Berna;<br/> 3=Lucerna;<br/> 4=Uri;<br/> 5=Svitto;<br/> 6=Obvaldo;<br/> 7=Nidvaldo;<br/> 8=Glarona;<br/> 9=Zugo;<br/> 10=Friborgo;<br/> 11=Soletta;<br/> 12=Basilea città;<br/> 13=Basilea campagna;<br/> 14=Sciaffusa;<br/> 15=Appenzello esterno;<br/> 16=Appenzello interno;<br/> 17=S. Gallo;<br/> 18=Grigioni;<br/> 19=Argovia;<br/> 20=Tutgovia;<br/> 21=Ticino;<br/> 22=Vaud;<br/> 23=Vallese;<br/> 24=Neuchâtel;<br/> 25=Ginevra;<br/> 26=Giura |
| MajorStatisticalRegion | Nomenclatura | Grande regione               | 1=Regione del Lemano;<br/> 2=Espace Mittelland;<br/> 3=Svizzera nordoccidentale;<br/> 4=Zurigo;<br/> 5=Svizzera orientale;<br/> 6=Svizzera centrale;<br/> 7=Ticino |
| CommunityType          | Nomenclatura | Tipo di comune    | 1=Comune urbano di un grande agglomerato;<br/> 2=Comune urbano di un agglomerato medio;<br/> 3=Comune urbano di un piccolo/fuori agglomerato;<br/> 4=Comune periurbano di elevata densità;<br/> 5=Comune periurbano di media densità;<br/> 6=Comune periurbano di bassa densità;<br/> 7=Comune di un centro rurale;<br/> 8=Comune rurale in situazione centrale;<br/> 9=Comune rurale periferico |
| SecondAppartement Quota | Boolean     | Quota di abitazioni secondarie del comune | Sì= più del 20%; no= fino al 20% |
| TaxBurden              | Nomenclatura | Carico fiscale nel comune in % (per un'economia domestica tipo) | 1=basso (0 fino a 5,1%)<br/>  2=medio (oltre 5,1 fino a 7,1%)<br/> 3=elevato (oltre 7,1%) |
| TravelTimeToCenters    | Nomenclatura | Distanza dai centri (media standardizzata) | 1=breve<br/> 2=media<br/> 3=lunga |
| PublicTransportQuality | Nomenclatura | Qualità dei trasporti pubblici | 1=Classe A<br/> 2=Classe B<br/> 3=Classe C<br/> 4=Classe D<br/> 5=Classe E |
| NoiseExposure | Nomenclatura | Inquinamento fonico aggregato (in Decibel)  | 1=0 fino a 45db<br/>  2=oltre 45 fino a 52db<br/> 3=oltre 52db |
| Slope          | Nomenclatura | Pendenza del terreno | 1=0 fino a 4 gradi<br/> 2=oltre 4 fino a 9 gradi<br/> 3=oltre 9 gradi|
| Exposure       | Nomenclatura | Esposizione del terreno (punti cardinali) | 1=Nord, nordovest, est, nordest<br/> 2=Ovest, sudovest, sud, sudest |
| LakeView       | Nomenclatura | Vista lago (in ha) | 1=0ha<br/> 2=oltre 0 fino a 100ha<br/> 3=oltre 100ha |
| MountainView   | Nomenclatura | Numero di cime visibili | 1=0 fino a 4 cime<br/> 2=5 fino a 13 cime<br/> 3=oltre 13 cime|
| DistanceToLakes| Nomenclatura | Distanza dal prossimo lago (in metri) | 1=0 fino a 100m<br/> 2=oltre 100m |
| DistanceToRivers| Nomenclatura | Distanza dal prossimo fiume (in metri) | 1=0 fino a 100m<br/> 2=oltre 100m |
| DistanceToHighVoltage PowerLines| Nomenclatura | Distanza dalla prossima linea ad alta tensione (in metri) | 1=0 fino a 100m<br/> 2=oltre 100m |
| YearOfConstruction GWR| Nomenclatura |Periodo di costruzione (dal REA. Non viene riportato nel file di output) | 1=fino al 1918;<br/> 2=1919-1945;<br/> 3=1946-1970;<br/> 4=1971-1990;<br/> 5=1991-2005;<br/> 6=2006-2015;<br/> 7=dal 2016 |
<br/>
La definizione dei campi nella tabella CenterStreets:
<br/>

<br/>

| Campo                    | Tipo        | Descrizione                              | Nomenclatura                                                                                                  |
| :---- | :---- | :---- | :---- |
| Street                 | String(200) | Via |
| ZipCode                | Number(4)   | NPA          |
| Community              | String(200) | Località           |
| EGID			 | Number(,0)  | Identificatore federale dell’edificio      |

<br/>
La definizione dei campi nella tabella CenterCommunities:
<br/>
<br/>

| Campo                    | Tipo        | Descrizione                              | Nomenclatura                                                                                                  |
| :---- | :---- | :---- | :---- |
| ZipCode                | Number(4)   | NPA           |
| Community              | String(200) | Località           |
| EGID			 | Number(,0)  | Identificatore federale dell’edificio     |

<br/>
La definizione dei campi nella tabella AlternativeZipcodes:
<br/>
<br/>

| Campo                    | Tipo        | Descrizione                              | Nomenclatura                                                                                                  |
| :---- | :---- | :---- | :---- |
| ZipCode original       | Number(4)   | NPA           |
| ZipCode alternativ     | Number(4)   | NPA          |







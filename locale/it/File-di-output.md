I dati di transazione del file di input e le informazioni sulla posizione del file REA/GEO sono combinati nel file di output. I dati di input sono arricchiti dai dati geolocalizzati tramite gli indirizzi degli immobili. Tuttavia, il file di output non contiene indirizzi o altri identificatori degli immobili. Per impostazione predefinita il punto e virgola è usato come separatore e il file è codificato “utf8”.<br/>
<br/>La definizione dei campi:
<br/>			
		
| Campo                    | Tipo        | Descrizione                              | Nomenclatura                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Data della transazione                      |
| Price                  | Number(,2)  | Prezzo di acquisto                         |
| ObjectType             | Nomenclatura | Tipo di immobile                                 | 1=casa unifamiliare; <br/> 2=appartamento                                                                        |
| SingleFamilyHouseType  | Nomenclatura | Tipo di casa unifamiliare                              | Categorie specifiche all’istituto di credito ([File di configurazione](File-di-configurazione))  |
| CondominiumType        | Nomenclatura | Tipo di appartamento                     | Categorie specifiche all’istituto di credito ([File di configurazione](File-di-configurazione)) |
| PrimaryOrSecondary<br/>Home | Nomenclatura | Utilizzo: abitazione primaria o secondaria          | 1=abitazione primaria; <br/> 2=abitazione secondaria                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenclatura | Utilizzo: uso proprio o affitto     | 1=uso proprio; <br/> 2=affitto                                                                                  |
| YearOfConstruction     | Number(4)| Anno di costruzione                | |
| LandArea               | Number(6)   | Superficie del fondo m2 (case unifamiliari) |
| VolumeOfBuilding       | Number(6)   | Volume m3 (case unifamiliari)   |
| StandardOfVolume| Nomenclature | Tipo di captazione volume| 1=GVA<br/>2=SIA416<br/>3=SIA116 
| NetLivingArea          | Number(6)   | Superficie abitabile netta m2                       |
| NumberOfRooms          | Number(2,1)   | Numero locali                         |
| NumberOfBathrooms      | Number(2)   | Numero bagni                  |
| NumberOfParkings       | Number(2)   | Numero posteggi          |
| ConstructionQuality    | Nomenclatura | Standard costruttivo                | Categorie specifiche all’istituto di credito ([File di configurazione](File-di-configurazione))  |
| PropertyCondition      | Nomenclatura | Stato dell'immobile                            | Categorie specifiche all’istituto di credito ([File di configurazione](File-di-configurazione))  |
| Canton             	 | Nomenclatura | Cantone                         | 1=Zurigo;<br/> 2=Berna;<br/> 3=Lucerna;<br/> 4=Uri;<br/> 5=Svitto;<br/> 6=Obvaldo;<br/> 7=Nidvaldo;<br/> 8=Glarona;<br/> 9=Zugo;<br/> 10=Friborgo;<br/> 11=Soletta;<br/> 12=Basilea città;<br/> 13=Basilea campagna;<br/> 14=Sciaffusa;<br/> 15=Appenzello esterno;<br/> 16=Appenzello interno;<br/> 17=S. Gallo;<br/> 18=Grigioni;<br/> 19=Argovia;<br/> 20=Tutgovia;<br/> 21=Ticino;<br/> 22=Vaud;<br/> 23=Vallese;<br/> 24=Neuchâtel;<br/> 25=Ginevra;<br/> 26=Giura |
| MajorStatisticalRegion | Nomenclatura | Grande regione               | 1=Regione del Lemano;<br/> 2=Espace Mittelland;<br/> 3=Svizzera nordoccidentale;<br/> 4=Zurigo;<br/> 5=Svizzera orientale;<br/> 6=Svizzera centrale;<br/> 7=Ticino |
| CommunityType          | Nomenclatura | Tipo di comune    | 1=Comune urbano di un grande agglomerato;<br/> 2=Comune urbano di un agglomerato medio;<br/> 3=Comune urbano di un piccolo/fuori agglomerato;<br/> 4=Comune periurbano di elevata densità;<br/> 5=Comune periurbano di media densità;<br/> 6=Comune periurbano di bassa densità;<br/> 7=Comune di un centro rurale;<br/> 8=Comune rurale in situazione centrale;<br/> 9=Comune rurale periferico |
| SecondAppartement Quota | Boolean     | Quota di abitazioni secondarie del comune | Sì= più del 20%; no= fino al 20% |
| TaxBurden              | Nomenclatura | Carico fiscale nel comune in % | 1=0 fino a 5.4%<br/>  2=oltre 5.4 fino a 6.8%<br/> 3=oltre 6.8% |
| TravelTimeToCenters    | Nomenclatura | Distanza dai centri in minuti | 1=0 fino a 11min<br/> 2=oltre 11 fino a 18min<br/> 3=oltre 18min |
| PublicTransportQuality | Nomenclatura | Qualità dei trasporti pubblici | 1=Classe A<br/> 2=Classe B<br/> 3=Classe C<br/> 4=Classe D<br/> 5=Classe E |
| NoiseExposure | Nomenclatura | Inquinamento fonico aggregato (in Decibel)  | 1=0 fino a 45db<br/>  2=oltre 45 fino a 52db<br/> 3=oltre 52db |
| Slope          | Nomenclatura | Pendenza del terreno | 1=0 fino a 4 gradi<br/> 2=oltre 4 fino a 9 gradi<br/> 3=oltre 9 gradi|
| Exposure       | Nomenclatura | Esposizione del terreno (punti cardinali) | 1=Nord, nordovest, est, nordest<br/> 2=Ovest, sudovest, sud, sudest |
| LakeView       | Nomenclatura | Vista lago (in ha) | 1=0ha<br/> 2=oltre 0 fino a 100ha<br/> 3=oltre 100ha |
| MountainView   | Nomenclatura | Numero di cime visibili | 1=0 fino a 4 cime<br/> 2=5 fino a 13 cime<br/> 3=oltre 13 cime|
| DistanceToLakes| Nomenclatura | Distanza dal prossimo lago (in metri) | 1=0 fino a 100m<br/> 2=oltre 100m |
| DistanceToRivers| Nomenclatura | Distanza dal prossimo fiume (in metri) | 1=0 fino a 100m<br/> 2=oltre 100m |
| DistanceToHighVoltage PowerLines| Nomenclatura | Distanza dalla prossima linea ad alta tensione (in metri) | 1=0 fino a 100m<br/> 2=oltre 100m |
|ValidationFlags*| Testo     | Codice di validazione dei dati della transazione immobiliare| |
| MatchingType | Nomenclatura | Tipo di accoppiamento degli indirizzi  | 0=collegamento esatto; <br/>1=collegamento al centro della via; <br/>2=collegamento NPA; <br/>3 e 4=collegamento non riuscito|

*Il campo «ValidationFlags» indica quali regole di validazione sono state violate per una definita transazione. Il codice di validazione è uguale alla somma delle ennesime potenze di 2, dove n rappresenta il numero corrispondente alla regola violata ([Validazione](Validazione)). La formula del codice di validazione per un’ipotetica transazione che viola, per esempio, le regole 1, 5 e 33 risulta così: 2<sup>1</sup> + 2<sup>5</sup> + 2<sup>33</sup> = 8589934626.

Oltre al file di output, l’applicazione IMPI produce un logfile. Vi sono contenute informazioni sulla qualità dell’accoppiamento degli indirizzi (MatchingType) e sulla validazione dei dati di input. A queste vengono aggiunte le nomenclature descritte nel file di configurazione. 


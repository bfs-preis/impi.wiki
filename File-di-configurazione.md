Le nomenclature utilizzate per le quattro variabili «Singlefamilyhousetype», «CondominiumType», «ConstructionQuality» e «PropertyCondition» e possono variare da partecipante a partecipante alla rilevazione. Per tener conto di queste differenze, i campi corrispondenti sono definiti come testo libero nell’applicazione IMPI. Ciò significa che i fornitori di dati possono registrare direttamente nel file di input le loro peculiari nomenclature. Quest’ultime sono specificate nel file di configurazione affinché l’UST possa esserne informato. Il file di configurazione, denominato “mapping.json”, è registrato nel medesimo repertorio dell’applicazione IMPI. L’applicazione trascrive infine le nomenclature dal file di configurazione ai logfile. Di seguito un esempio di file di configurazione:



```
   {"Mappings": {
        "CondominiumType": {
            "Appartamento ai piani": "1",
            "Attico": "2",
            "Pianterreno (con giardino)": "3",
            "Loft": "4"
        },
        "SingleFamilyHouseType":{
            "Indipendente": "1",
            "Gemella": "2",
            "A schiera: d'angolo": "3",
            "A schiera: centrale": "4",
            "Terrazzata": "5"
        }},
    "Scales":{
        "PropertyCondition": "1.0-5.0",
        "ConstructionQuality": "1.0-5.0"
    }}
```
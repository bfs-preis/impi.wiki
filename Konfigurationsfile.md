Bei den vier Variablen "Singlefamilyhousetype", "CondominiumType", «ConstructionQuality», «PropertyCondition» können die verwendeten Nomenklaturen von einem Berichterstatter zum anderen abweichen. Um diesen Unterschieden gerecht zu werden, sind die entsprechenden Felder im IMPI-Tool als Freitext konzipiert. Das heisst, die Berichterstatter können ihre spezifischen Kategorien in die Inputdatei schreiben. Damit das BFS Bescheid weiss, was die einzelnen Kategorien bedeuten, werden die spezifischen Nomenklaturen in ein Konfigurationsfile geschrieben. Das Konfigurationsfile wird anschliessend als «mapping.json» im selben Ordner wie das IMPI-Tool abgespeichert. Das IMPI-Tool schreibt die Nomenklaturen aus dem Konfigurationsfile jeweils automatisch in das Logfile. Untenstehend finden Sie ein Beispiel für das Mapping im Konfigurationsfile:


```
{
    "Mappings": {
        "CondominiumType": {
            "Geschosswohnung": "1",
            "Attikawohnung": "2",
            "Gartenwohnung": "3",
            "Loft": "4",
            "Andere": "5"
        },
        "SingleFamilyHouseType":{
            "Freistehend": "1",
            "Doppelhaushälfte": "2",
            "Reiheneckhaus": "3",
            "Reiheneckhaus": "4",
            "Terrassenhaus": "5"
        }
    },
    "Scales":{
        "PropertyCondition": "1.0-5.0",
        "ConstructionQuality": "1.0-5.0"
    }
}
```
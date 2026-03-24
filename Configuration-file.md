For the four variables ‘Single family house type’, ‘Condominium type’, ‘Construction quality’ and ‘Property condition’, the terminology used may vary from one respondent to another. To accommodate these differences, the corresponding fields in the IMPI tool are designed as free text. This means that respondents can enter their specific categories into the input file. To ensure that the FSO knows what the individual categories mean, the specific nomenclatures are written into a configuration file. The configuration file is then saved as ‘mapping.json’ in the same folder as the IMPI tool. The IMPI tool automatically writes the nomenclatures from the configuration file into the log file. Below is an example of the mapping in the configuration file:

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
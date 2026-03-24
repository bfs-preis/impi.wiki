For the four variables ‘Single family house type’, ‘Condominium type’, ‘Construction quality’ and ‘Property condition’, the terminology used may vary from one respondent to another. To accommodate these differences, the corresponding fields in the IMPI tool are designed as free text. This means that respondents can enter their specific categories into the input file. To ensure that the FSO knows what the individual categories mean, the specific nomenclatures are written into a configuration file. The configuration file is then saved as ‘mapping.json’ in the same folder as the IMPI tool. The IMPI tool automatically writes the nomenclatures from the configuration file into the log file. Below is an example of the mapping in the configuration file:

```
   {"Mappings": {
        "CondominiumType": {
            "Floor flat": "1",
            "Penthouse": "2",
            "Ground floor (with garden)": "3",
            "Loft": "4"
        },
        "SingleFamilyHouseType":{
            "Detached": "1",
            "Semi-Detached": "2",
            "Row house, corner": "3",
            "Row house, central": "4",
            "Terraced": "5"
        }},
    "Scales":{
        "PropertyCondition": "1.0-5.0",
        "ConstructionQuality": "1.0-5.0"
    }}
```
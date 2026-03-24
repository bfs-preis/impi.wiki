For the four variables ‘Single family house type’, ‘Condominium type’, ‘Construction quality’ and ‘Property condition’, the terminology used may vary from one respondent to another. To accommodate these differences, the corresponding fields in the IMPI tool are designed as free text. This means that respondents can enter their specific categories into the input file. To ensure that the FSO knows what the individual categories mean, the specific nomenclatures are written into a configuration file. The configuration file is then saved as ‘mapping.json’ in the same folder as the IMPI tool. The IMPI tool automatically writes the nomenclatures from the configuration file into the log file. Below is an example of the mapping in the configuration file:

   {"Mappings": {
        "CondominiumType": {
            "Geschosswohnung": "1",
            "Attikawohnung": "2",
            "Gartenwohnung": "3",
            "Loft": "4"
        },
        "SingleFamilyHouseType":{
            "Freistehend": "1",
            "Doppelhaushälfte": "2",
            "Reiheneckhaus": "3",
            "Reiheneckhaus": "4",
            "Terrassenhaus": "5"
        }},
    "Scales":{
        "PropertyCondition": "1.0-5.0",
        "ConstructionQuality": "1.0-5.0"
    }}
Les nomenclatures utilisées pour les quatre variables «Singlefamilyhousetype», «CondominiumType», «ConstructionQuality» et «PropertyCondition» peuvent varier pour chaque participant au relevé. Les champs correspondants du logiciel IMPI sont ainsi définis en format de texte libre pour en tenir compte. Ceci signifie que les fournisseurs de données peuvent introduire dans le fichier d’entrée leurs propres catégories pour les quatre variables citées ci-dessus. Afin que l’OFS sache que signifie chaque catégorie, les nomenclatures sont spécifiées dans un fichier de configuration. Celui-ci est nommé « mapping.json » et est enregistré dans le même répertoire que le logiciel IMPI. Le logiciel inscrit ensuite automatiquement les nomenclatures spécifiques du fichier de configuration dans le fichier journal (log).
Ci-après un exemple de fichier de configuration :




```
   {"Mappings": {
        "CondominiumType": {
            "Appartement": "1",
            "Appartement en attique": "2",
            "Appartement avec jardin": "3",
            "Loft": "4"
        },
        "SingleFamilyHouseType":{
            "Maison individuelle": "1",
            "Maison jumelée": "2",
            "Maison mitoyenne d'angle": "3",
            "Maison mitoyenne qui ne bénéficie pas d'une situation d'angle": "4",
            "Maison en terrasse": "5"
        }},
    "Scales":{
        "PropertyCondition": "1.0-5.0",
        "ConstructionQuality": "1.0-5.0"
    }}
```
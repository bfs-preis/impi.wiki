Das Mapping File ist im Json Format.
Hier kann definiert werden, welches Feld der Input Datei mit welchen Werten gemappt werden.
Es kann jedes Feld der Input Datei genutzt werden.
Im untenstehenden Beispiel wird das Feld "CondominiumType" gemappt.
Falls in der Input Datei im Feld "CondominiumType" die Werte "Geschosswohnung","Attikawohnung", usw.. stehen werden diese auf die entsprechende Nomenklatur Werte geändert.

zbsp:
`{`
    `"Mappings": {`
        `"CondominiumType": {`
            `"Geschosswohnung": "1",`
            `"Attikawohnung": "2",`
            `"Gartenwohnung": "3",`
            `"Loft": "4",`
            `"Andere": "5"`
        `},`
        `"SingleFamilyHouseType":{`
            
        `}`
    `},`
    `"Scales":{`
        `"PropertyCondition": "1-5"`
    `}`
`}`
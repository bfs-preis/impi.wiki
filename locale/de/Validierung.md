Im IMPI-Tool werden die Eingangsdaten der Berichterstatter validiert. Nach dem Anreicherungs- und Anonymisierungsprozess erscheint ein Statistikfenster, welches Auskunft zu den Resultaten dieser Validierung und zur Qualität des Adressabgleichs gibt. In der Übersicht werden nur Fehlertypen angezeigt, die mit einer "Redflag" gekennzeichnet sind. Dabei handelt es sich um schwerwiegende Datenfehler, welche korrigiert werden müssen. Für Informationen zu den restlichen Fehlertypen konsultieren Sie bitte die Log-Files, welche zusammen mit der Outputdatei ausgegeben werden. Im IMPI-Tool werden folgende Validierungsregeln angewendet:


1. TransactionDate is missing, RedFlag: true
2. TransactionDate Format ≠ Date, RedFlag: true
3. TransactionDate is not in the previous quarter, RedFlag: true
4. Price is missing, RedFlag: true
5. Price ≤ zero", RedFlag: true
6. Price Format ≠ Number, RedFlag: true
7. Street is missing, RedFlag: true
8. Street Format ≠ String(200), RedFlag: true
9. Streetnumber is missing, RedFlag: true
10. StreetNumber Format ≠ String(10), RedFlag: true
11. ZipCode is missing", RedFlag: true
12. ZipCode Format ≠ Number(4), RedFlag: true
13. Community is missing, RedFlag: true
14. Community Format ≠ String(200), RedFlag: true
15. Objecttype is missing, RedFlag: true
16. Objecttype ≠ Einfamilienhaus or Eigentumswohnung, RedFlag: true
17. ObjectType = Einfamilienhaus and VolumeOfBuilding is missing, RedFlag: true
18. ObjectType = Einfamilienhaus and VolumeOfBuilding ≤ zero, RedFlag: true
19. ObjectType = Einfamilienhaus and Format of VolumeOfBuilding ≠ Number(6), RedFlag: true
20. ObjectType = Einfamilienhaus and LandArea is missing, RedFlag: true
21. ObjectType = Einfamilienhaus and LandArea ≤ zero, RedFlag: true
22. ObjectType = Einfamilienhaus and Format of LandArea ≠ Number(6), RedFlag: true
23. ObjectType = Einfamilienhaus and SingleFamilyHouseType is missing, RedFlag: false
24. ObjectType = Einfamilienhaus and SingleFamilyHouseType ≠ Freistehend, Doppelhaushälfte, Reiheneckhaus, Reihenmittelhaus, Terrassenhaus, Andere, RedFlag: false -> Wurde deaktiviert 
25. ObjectType = Eigentumswohnung and NetLivingArea is missing, RedFlag: true
26. ObjectType = Eigentumswohnung and NetLivingArea ≤ zero, RedFlag: true
27. ObjectType = Eigentumswohnung and Format of NetLivingArea ≠ Number(4), RedFlag: true
28. ObjectType = Eigentumswohnung and CondominiumType is missing, RedFlag: false
29. ObjectType = Eigentumswohnung and CondominiumType ≠ Geschosswohnung, Attikawohnung, Gartenwohnung, Loft or Andere, RedFlag: false -> Wurde deaktiviert 
30. YearOfConstruction is missing, RedFlag: true
31. YearOfConstruction Format ≠ Number(4), RedFlag: true
32. NumberOfRooms is missing, RedFlag: false
33. NumberOfRooms ≤ zero, RedFlag: false
34. NumberOfRooms Format ≠ Number(2,1), RedFlag: false
35. NumberOfBathrooms is missing, RedFlag: false
36. NumberOfBathrooms < zero, RedFlag: false
37. NumberOfBathrooms Format ≠ Number(2), RedFlag: false
38. NumberOfParkings is missing, RedFlag: false
39. NumberOfParkings < zero, RedFlag: false
40. NumberOfParkings Format ≠ Number(2), RedFlag: false
41. ConstructionQuality is missing, RedFlag: false
42. ConstructionQuality ≠ schlecht, durchschnittlich, gut or sehr gut, RedFlag: false -> Wurde deaktiviert 
43. PropertyCondition is missing, RedFlag: false
44. PropertyCondition ≠ schlecht, intakt, saniert or neuwertig, RedFlag: false -> Wurde deaktiviert 
45. PrimaryOrSecondaryHome is missing, RedFlag: false
46. PrimaryOrSecondaryHome ≠ Erstwohnung or Zweitwohnung, RedFlag: false
47. OwnerOccupiedOrRented is missing, RedFlag: false
48. OwnerOccupiedOrRented ≠ selbstgenutzt or vermietet, RedFlag: false
49. ObjectType = Einfamilienhaus and StandardOfVolume is missing, RedFlag: false
50. ObjectType = Einfamilienhaus and StandardOfVolume ≠ GVA, SIA416 or SIA116, RedFlag: false
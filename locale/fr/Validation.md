Le logiciel IMPI valide les données d’entrée du fournisseur. Après le processus d’enrichissement et d’anonymisation, une fenêtre statistique apparaît pour indiquer les résultats de cette validation et la qualité de liaison des adresses. Dans l’aperçu, seulement les fautes caractérisées par un « Redflag » sont indiquées. Il s’agit de fautes graves des données qui devraient être corrigées. Pour des informations supplémentaires sur les autres types defautes, veuillez svp consulter les « fichiers Log » qui sont produits avec le fichier de sortie. Les règles de validation suivantes sont utilisées par le logiciel IMPI :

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
16. Objecttype ≠ Maison or Appartement, RedFlag: true
17. ObjectType = Maison and VolumeOfBuilding is missing, RedFlag: true
18. ObjectType = Maison and VolumeOfBuilding ≤ zero, RedFlag: true
19. ObjectType = Maison and Format of VolumeOfBuilding ≠ Number(6), RedFlag: true
20. ObjectType = Maison and LandArea is missing, RedFlag: true
21. ObjectType = Maison and LandArea ≤ zero, RedFlag: true
22. ObjectType = Maison and Format of LandArea ≠ Number(6), RedFlag: true
23. ObjectType = Maison and SingleFamilyHouseType is missing, RedFlag: false
24. ObjectType = Maison and SingleFamilyHouseType ≠ maison individuelle, maison jumelée, maison mitoyenne d'angle, maison mitoyenne qui ne bénéficie pas d'une situation d'angle, maison en terrasse or autre, RedFlag: false -> Règle désactivée
25. ObjectType = Appartement and NetLivingArea is missing, RedFlag: true
26. ObjectType = Appartement and NetLivingArea ≤ zero, RedFlag: true
27. ObjectType = Appartement and Format of NetLivingArea ≠ Number(4), RedFlag: true
28. ObjectType = Appartement and CondominiumType is missing, RedFlag: false
29. ObjectType = Appartement and CondominiumType ≠ appartement, appartement en attique, appartement avec jardin, loft or autre, RedFlag: false -> Règle désactivée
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
42. ConstructionQuality ≠ faible, moyenne, bonne or très bonne, RedFlag: false -> Règle désactivée
43. PropertyCondition is missing, RedFlag: false
44. PropertyCondition ≠ mauvais, non-rénové, renové or comme neuf, RedFlag: false -> Règle désactivée
45. PrimaryOrSecondaryHome is missing, RedFlag: false
46. PrimaryOrSecondaryHome ≠ résidence principale or résidence secondaire, RedFlag: false
47. OwnerOccupiedOrRented is missing, RedFlag: false
48. OwnerOccupiedOrRented ≠ logement à usage propre or logement offert en location, RedFlag: false
49. ObjectType = Maison and StandardOfVolume is missing, RedFlag: false
50. ObjectType = Maison and StandardOfVolume ≠ GVA, SIA416 or SIA116, RedFlag: false

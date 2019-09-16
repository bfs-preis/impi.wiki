L’IMPI-Tool convalida i dati di input dei fornitori di dati. Dopo il processo di arricchimento e anonimizzazione appare una grafica che fornisce informazioni sui risultati di questa validazione e sulla qualità della corrispondenza degli indirizzi. Nella grafica vengono visualizzati solo i tipi di errore contrassegnati con una "Red flag". Si tratta di gravi errori nei dati che devono essere corretti. Per informazioni sui tipi di errore rimanenti, consultare i log file che vengono emessi insieme al file di output. Le seguenti regole di validazione sono applicate nel software IMPI:
<br/>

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
16. Objecttype ≠ Casa unifamiliare o appartamento, RedFlag: true
17. ObjectType = Casa unifamiliare and VolumeOfBuilding is missing, RedFlag: true
18. ObjectType = Casa unifamiliare and VolumeOfBuilding ≤ zero, RedFlag: true
19. ObjectType = Casa unifamiliare and Format of VolumeOfBuilding ≠ Number(6), RedFlag: true
20. ObjectType = Casa unifamiliare and LandArea is missing, RedFlag: true
21. ObjectType = Casa unifamiliare and LandArea ≤ zero, RedFlag: true
22. ObjectType = Casa unifamiliare and Format of LandArea ≠ Number(6), RedFlag: true
23. ObjectType = Casa unifamiliare and SingleFamilyHouseType is missing, RedFlag: false
24. ObjectType = Casa unifamiliare and SingleFamilyHouseType ≠ indipendente; gemella; a schiera: d'angolo; a schiera: centrale; terrazzata; altro, RedFlag: false -> Regola disattivata 
25. ObjectType = Appartemento and NetLivingArea is missing, RedFlag: true
26. ObjectType = Appartemento and NetLivingArea ≤ zero, RedFlag: true
27. ObjectType = Appartemento and Format of NetLivingArea ≠ Number(4), RedFlag: true
28. ObjectType = Appartemento and CondominiumType is missing, RedFlag: false
29. ObjectType = Appartemento and CondominiumType ≠ appartamento ai piani; attico; pianterreno (con giardino); loft; altro, RedFlag: false -> Regola disattivata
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
42. ConstructionQuality ≠ pessimo; medio; buono; ottimo, RedFlag: false -> Regola disattivata
43. PropertyCondition is missing, RedFlag: false
44. PropertyCondition ≠ pessimo; integro; risanato; come nuovo, nuovo, RedFlag: false -> Regola disattivata
45. PrimaryOrSecondaryHome is missing, RedFlag: false
46. PrimaryOrSecondaryHome ≠ abitazione primaria; abitazione secondaria, RedFlag: false
47. OwnerOccupiedOrRented is missing, RedFlag: false
48. OwnerOccupiedOrRented ≠ uso proprio; affitto, RedFlag: false
49. ObjectType = Casa unifamiliare and StandardOfVolume is missing, RedFlag: false
50. ObjectType = Casa unifamiliare and StandardOfVolume ≠ GVA, SIA416 or SIA116, RedFlag: false
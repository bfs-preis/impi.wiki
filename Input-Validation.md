The IMPI tool validates the input data provided by the reporters. Following the data enrichment and anonymisation process, a statistics window appears, providing information on the results of this validation and the quality of the address matching. The overview displays only error types marked with a ‘red flag’. These are serious data errors that must be corrected. For information on the remaining error types, please consult the log files, which are output together with the output file. The following validation rules are applied in the IMPI tool:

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
16. Objecttype ≠ Single family house or condominium, RedFlag: true
17. ObjectType = Single family house and VolumeOfBuilding is missing, RedFlag: true
18. ObjectType = Single family house and VolumeOfBuilding ≤ zero, RedFlag: true
19. ObjectType = Single family house and Format of VolumeOfBuilding ≠ Number(6), RedFlag: true
20. ObjectType = Single family house and LandArea is missing, RedFlag: true
21. ObjectType = Single family house and LandArea ≤ zero, RedFlag: true
22. ObjectType = Single family house and Format of LandArea ≠ Number(6), RedFlag: true
23. ObjectType = Single family house and SingleFamilyHouseType is missing, RedFlag: false
24. ObjectType = Single family house and SingleFamilyHouseType ≠ accepted Single family house types, RedFlag: false -> was disabled
25. ObjectType = Condominium and NetLivingArea is missing, RedFlag: true
26. ObjectType = Condominium and NetLivingArea ≤ zero, RedFlag: true
27. ObjectType = Condominium and Format of NetLivingArea ≠ Number(4), RedFlag: true
28. ObjectType = Condominium and CondominiumType is missing, RedFlag: false
29. ObjectType = Condominium and CondominiumType ≠ accepted Condominium types, RedFlag: false -> was disabled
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
42. ConstructionQuality ≠ accepted Construction qualities, RedFlag: false -> was disabled
43. PropertyCondition is missing, RedFlag: false
44. PropertyCondition ≠ accepted Property conditions, RedFlag: false -> was disabled
45. PrimaryOrSecondaryHome is missing, RedFlag: false
46. PrimaryOrSecondaryHome ≠ Primary home or Secondary home, RedFlag: false
47. OwnerOccupiedOrRented is missing, RedFlag: false
48. OwnerOccupiedOrRented ≠ Owner occupied or rented, RedFlag: false
49. ObjectType = Single family house and StandardOfVolume is missing, RedFlag: false
50. ObjectType = Single family house and StandardOfVolume ≠ GVA, SIA416 or SIA116, RedFlag: false
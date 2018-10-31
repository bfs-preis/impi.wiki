
***
Welcome to the impi wiki!

Inhalt

- [Installation](#installation)
    - [Download](#download)
    - [Installation Windows](#installation-windows)
        - [Setup](#setup)
        - [Manuell](#manuell)
    - [Installation Linux](#installation-linux)
        - [AppImage](#appimage)
- [Input Datei](#input-datei)
- [Geo Datenbank](#geo-datenbank)
- [Verarbeitung](#Verarbeitung)
- [Kommandozeile](#kommandozeile)
    - [help](#help)
    - [cli](#cli)
    - [result](#result)

# Installation 

## Download
Der Neuste Release kann unter <https://github.com/bfs-preis/impi/releases> runtergeladen werden.

| Dateien                        | Type           |
| ------------------------------ | -------------- |
| impi-{version}-x86_64.AppImage | Linux AppImage |
| impi-win-build.zip             | Windows Build  |
| ImPI.Setup.{version}.exe       | Windows Setup  |


## Installation Windows

### Setup
Die Datei `ImPI.Setup.{version}.exe` runterladen.(Eventuel muss die Datei noch Unblocked werden -->Properties-->Unblock)

Danach das Setup starten. (Wird unter `{SystemDrive}:\Users\{Benutzer}\AppData\Local\Programs\impi` installiert)

Danach kann das Programm via StartMenu gestartet werden.


### Manuell
Die Datei `impi-win-build.zip` runterladen und entpacken.

Danach die Datei `ImPi.exe` starten. (Eventuel muss die Datei noch Unblocked werden -->Properties-->Unblock)

## Installation Linux

### AppImage
Die Datei `impi-{version}-x86_64.AppImage` runterladen.

Das Datei muss ausführbar gemacht werden. (`chmod a+x impi-{version}-x86_64.AppImage`)

Danach kann die Datei ausgeführt werden.
# Input Datei
[Spezifikation](InputFile)
# Geo Datenbank

# Verarbeitung
## Validierungsregeln
### 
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
24. ObjectType = Einfamilienhaus and SingleFamilyHouseType ≠ Freistehend, Doppelhaushälfte, Reiheneckhaus, Reihenmittelhaus, Terrassenhaus, Andere, RedFlag: false
25. ObjectType = Eigentumswohnung and NetLivingArea is missing, RedFlag: true
26- ObjectType = Eigentumswohnung and NetLivingArea ≤ zero, RedFlag: true
27. ObjectType = Eigentumswohnung and Format of NetLivingArea ≠ Number(4), RedFlag: true
28. ObjectType = Eigentumswohnung and CondominiumType is missing, RedFlag: false
29. ObjectType = Eigentumswohnung and CondominiumType ≠ Geschosswohnung, Attikawohnung, Gartenwohnung, Loft or Andere, RedFlag: false
30. YearOfConstruction is missing, RedFlag: true
31. YearOfConstruction != 1,2,3,4,5,6,7, RedFlag: true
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
42. ConstructionQuality ≠ schlecht, durchschnittlich, gut or sehr gut, RedFlag: false
43. PropertyCondition is missing, RedFlag: false
44. PropertyCondition ≠ schlecht, intakt, saniert or neuwertig, RedFlag: false
45. PrimaryOrSecondaryHome is missing, RedFlag: false
46. PrimaryOrSecondaryHome ≠ Erstwohnung or Zweitwohnung, RedFlag: false
47. OwnerOccupiedOrRented is missing, RedFlag: false
48. OwnerOccupiedOrRented ≠ sebstgenutzt or vermietet, RedFlag: false

# Kommandozeile

## help
Zeigt die Kommandozeilen Hilfe an.

```
ImPI.exe --help
```

## cli
Startet ImPI im Kommandlinemode. Dazu müssen die benötigten Argumente übergeben werden.

```
ImPI.exe cli {Options}                                                       
                                                                           
Options:                                                                        
  --loglevel, -l         sets the loglevel for file and console ('error','warn', 'info', 'verbose', 'debug', 'silly')[default: "error"]

  --help                 Show help                                     [boolean]

  --version              Show version number                           [boolean]

  --dbfile, --db         the geo db file from BFS            [string] [required]

  --inputcsvfile, --csv  the input file                      [string] [required]

  --outputdir, --out     the output directory (defaults to current directoy)[string] [default: "."]

  --csvencoding, --enc   the encoding used in the input csv file('utf8','ansi','macintosh') [string] [default: "utf8"]

  --csvseparator, --sep  the separator char used in the input csv file [string] [default: ";"]
```

## result

Zeigt die Graphische Resultat Übersicht einer Output Datei an.

Wenn keine Output Datei angeben wird, muss zuerst eine ausgewählt werden (FileOpenDialog).

```
ImPI.exe result {File} {Options} 

Positionals:
  file  a result zip File                                 [string] [default: ""]

Options:
  --loglevel, -l  sets the loglevel for file and console ('error', 'warn','info', 'verbose', 'debug', 'silly')[default: "error"]
  --help          Show help                                            [boolean]
  --version       Show version number                                  [boolean]
  ```
***

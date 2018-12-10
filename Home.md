
***
Welcome to the impi wiki!

Inhalt
- [IMPI-Tool](#impi-tool)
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
- [Outputdatei](#Outputdatei)
- [Kommandozeile](#kommandozeile)
    - [help](#help)
    - [cli](#cli)
    - [result](#result)


# IMPI-Tool
Das IMPI-Tool wurde vom Bundesamt für Statistik (BFS) in Zusammenarbeit mit der Schweizerischen Bankiervereinigung (SBVg) entwickelt und wird im Rahmen der Erhebung zum Schweizerischen Immobilienpreisindex (IMPI) verwendet. Es ermöglicht den berichterstattenden Hypothekarinstituten eine Datenlieferung ohne Adresse der gehandelten Immobilien. 

Beim IMPI-Tool handelt es sich um eine «Stand alone»-Software. Sein Betrieb erfordert keine Integration in das IT-System der Bank. Das Modul gibt es in der Version für das Betriebssystem Windows und in der Version für Linux. Das Tool ist «open source» und der Source Code ist einsehbar. Das BFS-IT-Modul kann vom Hypothekarinstitut selber oder von einer externen Stelle (bspw. mandatierte Drittstelle) betrieben werden. Das Tool kann entweder manuell verwendet oder via Commandline angesteuert werden.

Die Berichterstatter bereiten quartalsweise die Informationen zu den Immobilientransaktionen des vergangenen Quartals in Form einer csv-Datei vor (Link Inputdatei). Diese wird anschliessend zusammen mit der GWR/GEO-Datei (Link GWR/GEO-Datei), welche das BFS jeweils im Vorfeld den Banken zukommen lässt, in das IMPI-Tool eingelesen. Das Tool validiert die Eingansdaten (Link Validierung) und reichert sie mit Informationen aus der GWR/GEO-Datei an. Die resultierende Outputdatei (Link Outputdatei) enthält keine Objektadressen mehr und ist anschliessend bereit für den Versand an das BFS.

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
[Spezifikation](GWR-GEO-Datei)
# Verarbeitung
[Validierungsregeln](Validierungsregeln)
# Outputdatei
[Spezifikation](Outputdatei)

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

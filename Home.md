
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
- [Outputdatei](#Outputdatei)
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

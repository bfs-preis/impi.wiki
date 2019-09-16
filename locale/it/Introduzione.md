# Applicazione IMPI

L’applicazione IMPI è stata sviluppata dall'Ufficio federale di statistica (UST) in collaborazione con l'Associazione svizzera dei banchieri (ASB) ed è utilizzata nella rilevazione per l'Indice svizzero dei prezzi immobiliari (IMPI). Consente agli istituti ipotecari che partecipano alla rilevazione di trasmettere all'UST i dati riguardanti le transazioni immobiliari finanziate senza gli indirizzi degli immobili.

L’applicazione IMPI è un software “stand-alone”. Il suo funzionamento non richiede l'integrazione nel sistema informatico dell’utilizzatore. Il software è disponibile nelle versioni per i sistemi operativi Windows e Linux. Lo strumento è "open source" e il codice sorgente è completamente consultabile. Può essere gestito dal fornitore dei dati stesso o da un organismo esterno (ad es. un terzo incaricato). Il programma può essere attivato tramite un’interfaccia grafica o da linee di comando.

I fornitori dei dati preparano trimestralmente le informazioni sulle transazioni immobiliari del trimestre precedente sotto forma di file csv ([file di input](File-di-input)). Questo viene poi importato nell’applicazione IMPI insieme al [file REA/GEO](File-REA-GEO), che l'UST invia in anticipo ai partecipanti alla rilevazione. Lo strumento convalida i dati di input ([validazione](Validazione)) e li arricchisce con le informazioni del file REA/GEO. I dati di input sono arricchiti da quelli geolocalizzati tramite gli indirizzi degli immobili. Il [file di output](File-di-output)  risultante non contiene più gli indirizzi ed è pronto per essere inviato all’UST.

# Download
L'ultima versione del software può essere scaricata da <https://github.com/bfs-preis/impi/releases> .

| File                           | Tipo           |
| ------------------------------ | -------------- |
| impi-win-build.zip             | Windows Build  |
| IMPI.Setup.{version}.exe | Windows Setup|
| impi-{version}-x86_64.AppImage | Linux AppImage 64bit|
| impi-cli-{version}-.tar.gz     | Linux Commandline |

## Versione per Windows

### Manuale
Scaricare il file `impi-win-build.zip` e decomprimerlo.
Quindi avviare il file `IMPI.exe` (il file potrebbe dover essere sbloccato --> Properties --> Unblock).

### Setup
Scaricare il file `IMPI.Setup.{version}.exe` (il file potrebbe dover essere sbloccato --> Properties --> Unblock).
Avviare il setup (installato sotto `{SystemDrive}:\Users\{User}\AppData\Local\Programmi\impi`)
Quindi il programma può essere avviato tramite il menu Start.

## Versione Linux

### AppImage
Scaricare il file `impi-{version}-x86_64.AppImage`.
Il file deve essere reso eseguibile. (`chmod a+x impi-{versione}-x86_64.AppImage`)
Il file può quindi essere eseguito.

### Command line

#### help
Visualizza la guida sulle Command line. 

```
IMPI.exe --help
```

#### cli
Avvia l'IMPI-Tool in modalità Command line. I parametri richiesti devono essere attribuiti.

```
IMPI.exe cli {Options}                                                       
                                                                           
Options:                                                                        
  --loglevel, -l         sets the loglevel for file and console ('error','warn', 'info', 'verbose', 'debug', 'silly')[default: "error"]
  --help                 Show help                                     [boolean]
  --version              Show version number                           [boolean]
  --dbfile, --db         the geo db file from BFS            [string] [required]
  --inputcsvfile, --csv  the input file                      [string] [required]
  --outputdir, --out     the output directory (defaults to current directoy)[string] [default: "."]
  --csvencoding, --enc   the encoding used in the input csv file('windows1252','utf8','iso88591','macintosh') [string] [default: "windows1252"]
  --csvseparator, --sep  the separator char used in the input csv file [string] [default: ";"]
  --sedexsenderid, --sed the sedex sender id used in the envelope [string] [default: ""]                                               
  --kfactor, --kf        executes k factor test   [boolean] [default: "false"]      
```

#### result
Visualizza graficamente il risultato per un file di output.
Se non è specificato nessun file di output, bisogna prima selezionarne uno (FileOpenDialog).

```
IMPI.exe result {File} {Options} 

Positionals:
  file  a result zip File                                 [string] [default: ""]

Options:
  --loglevel, -l  sets the loglevel for file and console ('error', 'warn','info', 'verbose', 'debug', 'silly')[default: "error"]
  --help          Show help                                            [boolean]
  --version       Show version number                                  [boolean]
  ```
***

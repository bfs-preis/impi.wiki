# Logiciel IMPI

Le logiciel IMPI a été développé par l’Office fédéral de la statistique (OFS) en collaboration avec l’Association suisse des banquiers (ASB) et est utilisé dans le cadre du relevé de données pour l’Indice suisse des prix de l’immobilier (IMPI). Il permet aux instituts hypothécaires fournisseurs de données une livraison sans adresses, donc anonymisée, des données.

Le logiciel IMPI fonctionne de manière « stand alone ». Son utilisation n’exige aucune intégration dans le système IT du fournisseur de données. Il existe une version du logiciel pour le système d’exploitation Windows et une version pour Linux. Le logiciel est « open source », et son code source  est consultable dans son intégralité. Il peut être exploité par l’institut hypothécaire lui-même ou par un tiers (p. ex. mandaté par le fournisseur des données). Le logiciel peut être exploité via une interface utilisateur ou par ligne de commande.

Les fournisseurs de données préparent chaque trimestre les informations concernant les transactions immobilières du dernier trimestre dans la forme d’un fichier csv ([fichier d’entrée](Fichier-d'entrée)). Celui-ci est importé dans le logiciel IMPI avec le [fichier RegBL/Géo](Fichier-RegBL-Géo), qui est livré à l’avance par l’OFS aux fournisseurs de données. Le logiciel valide les données d’entrée ([validation](Validation)) et les enrichit avec les informations du fichier RegBL/Géo. L’enrichissement des données d’entrée avec les données du RegBL/Géo se fait par le biais de l’adresse de l’immeuble. Le [fichier de sortie](Fichier-de-sortie) qui en résulte ne contient plus d’adresse et est prêt pour l’envoi à l’OFS.

# Téléchargement

La version plus récente peut être téléchargée à l’adresse https://github.com/bfs-preis/impi/releases


| Fichiers                       | Type           |
| ------------------------------ | -------------- |
| impi-win-build.zip             | Windows Build  |
| IMPI.Setup.{version}.exe | Windows Setup|
| impi-{version}-x86_64.AppImage | Linux AppImage 64bit|
| impi-cli-{version}-.tar.gz     | Linux Commandline |


## Version Windows

### Manuellement

Télécharger et décompresser (dézipper) le fichier `impi-win-build.zip`.

Ensuite démarrer le fichier IMPI.exe (éventuellement il faut d’abord débloquer le fichier -->Properties-->Unblock).

### Setup

Télécharger le fichier `IMPI.Setup.{version}.exe` (éventuellement il faut d’abord débloquer le fichier --> Properties --> Unblock).

Ensuite démarrer le Setup (il est installé sous `{SystemDrive}:\Users\{Utilisateur}\AppData\Local\Programs\impi`).

Après, le logiciel peut être démarré par le menu de démarrage.

## Version Linux

### AppImage

Télécharger le fichier `impi-{version}-x86_64.AppImage`.

Le fichier doit être exécutable (`chmod a+x impi-{version}-x86_64.AppImage`).

Ensuite le fichier peut être exécuté.

### Ligne de commande

#### help
Montre l’aide de la ligne de commande.

```
IMPI.exe --help
```

#### cli
Démarre IMPI en mode ligne de commande. Pour ce faire, il faut transmettre les arguments nécessaires.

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
Affiche l’aperçu graphique du résultat d’un fichier de sortie.
Si aucun fichier de sortie n’est indiqué, il faut d’abord en choisir un (FileOpenDialog).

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

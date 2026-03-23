# IMPI tool
The IMPI tool was developed by the Federal Statistical Office (FSO) in collaboration with the Swiss Bankers Association (SBA) and is used as part of the Swiss Property Price Index (IMPI) survey. It enables reporting mortgage institutions to submit data without providing the addresses of the properties involved.

The IMPI tool is a ‘stand-alone’ software application. Its operation does not require integration into the data provider’s IT system. The module is available in versions for the Windows operating system and for Linux. The tool is ‘open source’ and the source code is available for inspection. It can be operated by the mortgage institution itself or by an external body (e.g. an appointed third party). The tool can be used either via the GUI or controlled via the command line.

Reporters prepare the information on property transactions from the previous quarter on a quarterly basis in the form of a CSV file ([Input file](Input_file)). This is then imported into the IMPI tool together with the [GWR-GEO database](GWR-GEO-database), which the FSO sends to the banks in advance. The tool validates the input data ([Input Validation](Input_Validation)) and enriches it with information from the GWR-GEO database. The enrichment of the input data with the GWR-GEO database is carried out via property address. The resulting [output file](output file) no longer contains any property addresses and is then ready for submission to the FSO.

# Download
The latest release can be downloaded from <https://github.com/bfs-preis/impi/releases>.

| Files                          | Type           |
| ------------------------------ | -------------- |
| impi-win-build.zip             | Windows Build  |
| IMPI.Setup.{version}.exe | Windows Setup|
| impi-{version}-x86_64.AppImage | Linux AppImage 64bit|
| impi-cli-{version}-.tar.gz     | Linux Commandline |


## Windows Version

### Manual
Download and extract the file `impi-win-build.zip`.

Then run the file `IMPI.exe`. (You may need to unblock the file first --> Properties --> Unblock)

### Setup
Download the file `IMPI.Setup.{version}.exe`. (You may need to unblock the file --> Properties --> Unblock)

Then run the setup. (It will be installed in `{SystemDrive}:\Users\{User}\AppData\Local\Programs\impi`)

The programme can then be launched via the Start Menu.

## Linux Version

### AppImage
Download the file `impi-{version}-x86_64.AppImage`.

The file must be made executable. (`chmod a+x impi-{version}-x86_64.AppImage`)

The file can then be run.

### Commandline

#### help
Displays the commandline help.

```
IMPI.exe --help
```

#### cli
Launches IMPI in commandline mode. To do this, the required arguments must be passed.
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

Displays a graphical summary of the results from an output file.
If no output file is specified, one must first be selected (FileOpenDialog).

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

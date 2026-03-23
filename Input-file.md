In the Input file, the reporter records information on property transactions from the previous quarter. In addition to the transaction date and price, this includes details on the physical characteristics (structural variables) and the use of the properties. The input file is a CSV file.
By default, a semicolon is used as the separator and “windows1252” as the encoding. The first row must consist of the field names.

The definition of the fields:
			
		
| Field                  | Type        | Description                               | Nomenclature                                                                                                  |
| :--- | :--- | :--- | :--- |
| TransactionDate        | String (DD.MM.YYYY)        | Transaction date                          |
| Price                  | Number(,2)  | Final purchase price                       |
| Street                 | String(200) | Street name       |
| StreetNumber           | String(10)  | Street number     |
| ZipCode                | Number(4)   | Zip Code           |
| Community              | String(200) | Municipality       |
| ObjectType             | Nomenclature | Object type                                | 1=Single family house<br/> 2=Condominium                                                                        |
| SingleFamilyHouseType  | Nomenclature | Single family house type | Reporter specific categories (see [Configuration file](Configuration file))|
| CondominiumType        | Nomenclature | Condominium type  | Reporter specific categories (see [Configuration file](Configuration file))|
| PrimaryOrSecondary<br/>Home | Nomenclature | Usage: Primary or secondary home    | 1=Primary home<br/> 2=Secondary home                                                                                |
| OwnerOccupiedOr<br/>Rented  | Nomenclature | Usage: Owner occupied or rented     | 1=Owner occupied<br/> 2=Rented                                                                                 |
| YearOfConstruction     | Number(4)| Year of construction               | |
| LandArea               | Number(6)   | Land area (for Single family houses) |
| VolumeOfBuilding       | Number(6)   | Volume of building (for Single family houses)          |
| StandardOfVolume| Nomenclature | Standard of volume | 1=GVA<br/>2=SIA416<br/>3=SIA116 
| NetLivingArea          | Number(6)   | Net living area (for Condominiums)     |
| NumberOfRooms          | Number(2,1)   | Number of rooms                             |
| NumberOfBathrooms      | Number(2)   | Number of bathrooms                         |
| NumberOfParkings       | Number(2)   | Number of parkings                         |
| ConstructionQuality    | Nomenclature | Construction quality   | Reporter specific categories (see [Configuration file](Configuration file)) |
| PropertyCondition      | Nomenclature | Property condition    | Reporter specific categories (see [Configuration file](Configuration file)) |

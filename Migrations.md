| Migration | Description |
| ------------- |:-------------:|
| `CreateGovernmentalUnitAreasTable ` | This table stores the PostGIS data for countries, states and other local governmental units or entities.  |
| `CreateTaxAreasTable ` | This table stores the association between a tax and a governmental unit. A single governmental unit area may be associated with many taxes. |
| `CreateTaxInformationTable ` | This table stores associations between a user and different types of tax information. |
| `CreateFederalIncomeTaxInformationTable ` | This table is for user `FederalIncome` tax information. |
| `CreateAlabamaIncomeTaxInformationTable ` | This table is for user `AlabamaIncome` tax information. |
| `InsertTaxData ` | This migration inserts the default tax data into the above tables.  |

The following governmental units and tax classes are included in the default tax data.

# US
```
FederalIncome
FederalUnemployment
Medicare
MedicareEmployer
SocialSecurity
SocialSecurityEmployer
```
## Alabama
```
AlabamaIncome
AlabamaUnemployment
```
### Attalla
```
AttallaOccupational
```
### Auburn
```
AuburnOccupational
```
### BearCreek
```
BearCreekOccupational
```
### Bessemer
```
BessemerOccupational
```
### Birmingham
```
BirminghamOccupational
```
### Brilliant
```
BrilliantOccupational
```
### Fairfield
```
FairfieldOccupational
```
### Gadsden
```
GadsdenOccupational
```
### Glencoe
```
GlencoeOccupational
```
### Goodwater
```
GoodwaterOccupational
```
### Guin
```
GuinOccupational
```
### Hackleburg
```
HackleburgOccupational
```
### Haleyville
```
HaleyvilleOccupational
```
### Hamilton
```
HamiltonOccupational
```
### Leeds
```
LeedsOccupational
```
### Lynn
```
LynnOccupational
```
### Midfield
```
MidfieldOccupational
```
### Mosses
```
MossesOccupational
```
### Opelika
```
OpelikaOccupational
```
### RainbowCity
```
RainbowCityOccupational
```
### RedBay
```
RedBayOccupational
```
### Shorter
```
ShorterOccupational
```
### Southside
```
SouthsideOccupational
```
### Sulligent
```
SulligentOccupational
```
### Tuskegee
```
TuskegeeOccupational
```

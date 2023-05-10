# Changelog

| _Version_ | _Date_ | _Author_ | _Comment_ |
| --- | --- | --- | --- |
| 0.1 | 09.05.2023 | Samara Dominik | Created, set up basic structure |
| 0.2 | 09.05.2023 | Marcel Hintze  | Add Implementation |
| 0.3 | 10.05.2023 | Samara Dominik | Added Scope, Glossary |


# Table of contents
- [1 Scope](#1-Scope)
- [2 Glossary](#2-Glossary)
- [3 Module Requirements](#3-Module-Requirements)
  * [3.1 User View](#31-User-View)
  * [3.2 Requirements](#32-Requirements)
  * [3.3 Module Context](#33-Module-Context)
- [4 Analysis](#4-Analysis)
- [5 Design](#5-Design)
- [6 Implementation](#6-Implementation)
- [7 Module Tests](#7-Module-Tests)

# 1 Scope
The primary focus of the 'Display Assets' module is to handle the rendering and presentation of assets and their associated data obtained from a JSON file provided by the AAS server
# 2 Glossary
* AAS: Asset Administration Shell
* AASX: file format to store an asset
# 3 Module Requirements
## 3.1 User View
## 3.2 Requirements
## 3.3 Module Context
# 4 Analysis
# 5 Design
# 6 Implementation
The assets are stored in a JSON including the asset-data and submodels.
```json
{
    "idShort": "Norgren_B84G_4GK_AP3_RME",
    "id": "https://www.norgren.com/ids/aas/4DEF2ED7",
    "idEncoded": "aHR0cHM6Ly93d3cubm9yZ3Jlbi5jb20vaWRzL2Fhcy80REVGMkVENw==",
    "apiVersion": 3,
    "Nameplate": {"Data"},
    "ArticleInformation": {"Data"},
    "...More Submodles"
}
```
Every asset in the JSON is mapped to a button. These buttons are listed one below the other on the website.
Every submodel of one asset is mapped to a button with the submodels name on it. Theses buttons are on the detail view of the associated asset.
# 7 Module Tests
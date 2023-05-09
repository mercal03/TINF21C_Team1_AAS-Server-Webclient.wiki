# Changelog

| _Version_ | _Date_ | _Author_ | _Comment_ |
| --- | --- | --- | --- |
| 0.1 | 09.05.2023 | Samara Dominik | Created, set up basic structure |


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
# 2 Glossary
# 3 Module Requirements
## 3.1 User View
## 3.2 Requirements
## 3.3 Module Context
# 4 Analysis
# 5 Design
# 6 Implementation
The JavaScript fetch API is used to do the requests to the AASX server when the user adds a server address. All the available assets that a server provides are requestsed from `<serverAddress>/shells`. This endpoint returns a list of strings like the following:
```json
{
}
```
A further request is then sent to the server for each submodel of an asset. These submodels are requestsd from `<serverAddress>/shells/assetID/submodels/submodelID/submodel`. This request returns all data to the requested submodel. A JSON of every asset and every submodel is locally stored in the browser after all requests are finished.
# 7 Module Tests
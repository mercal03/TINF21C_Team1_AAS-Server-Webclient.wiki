# Changelog

| _Version_ | _Date_ | _Author_ | _Comment_ |
| --- | --- | --- | --- |
| 0.1 | 09.05.2023 | Samara Dominik | Created, set up basic structure |
| 0.2 | 09.05.2023 | Marcel Hintze | Added Implementation |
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
Error handling plays a vital role in ensuring the usability and reliability of our webclient. As an integral part of our project, we have implemented robust error handling mechanisms to provide users with immediate feedback and guidance in case of any issues or failures. 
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
When the searchbar can't find a asset the following errormessage will be shown:

![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96146029/2f92736f-e67d-4efe-9df8-451ca3e2e9b7)

When the user enters a text as the server address that isn't an url the webclient will throw an alert to the user. To do that the input is checked wether it has 'http' at the beginning or not.

When the user wants to sort the assets by year but there isn't an asset with year data the webclient will thow an alert to the user.
# 7 Module Tests
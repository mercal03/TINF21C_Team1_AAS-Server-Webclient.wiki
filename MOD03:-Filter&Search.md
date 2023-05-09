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
 This module focuses on searching and filtering assets by user input. 
# 2 Glossary
# 3 Module Requirements
## 3.1 User View
Once the user has entered the site and loaded a server, there is the possibility to filter by year and manufacturer name or search directly for an asset using a search box. If the user clicks on the year filtering, a drop-down menu with sorting options opens. If the user clicks on the manufacturer name, a drop-down menu also opens with the selection of the Manufacturer-Name.
## 3.2 Requirements
### /LF10/ Import Server
The webpage should be able to import a server by its URL and display its content.
### /LF20/ Server validation
The system shall be able to detect false server-URLs when adding a new server and throw an error to the user.
### /LF30/ Error handling
The system shall be able to handle errors (no entries found, unexpected errors, false server-URL, …) and throw an error to the user.
### /LF40/ Display content in a clear way
The entries including the digital twins are shown in a clear and readable way as a list one entry under the other.
### /LF50/ Display digital twin
The user should be able to see more information about the digital twin.
### /LF60/ Sort by year
The user should be able to sort the displayed assets by manufacturer year.
### /LF70/ Filter for manufacturer
The user should be able to filter the assets by manufacturer.
### /LF80/ Search for digital twin
The user can search for digital twins by entering the name of the asset.

## 3.3 Module Context
# 4 Analysis
# 5 Design
# 6 Implementation
All functions are implemented with java script. T.b.d. 
## /LF60/ Sort by year
Filtering by year is done via a dropdown menu. The user selects the type of sorting in the dropdown menu. "Oldest first" or "Newest first". With this input, the assets are sorted by year in ascending or descending order and then output. Since there are also assets without dates, they are appended below the sorted array.
## /LF70/ Filter for manufacturer
After selecting a server, the names of the manufacturers are read from the assets and stored in an array. These are then output as a dropdown under the manufacturer filter. The user can then click on a manufacturer name. The clicked name contains an associated value that can be used to query the assets for the manufacturer name. The assets are then displayed with the associated manufacturer name. You can also search for a manufacturer directly using an input field. The user enters a string that is used to check whether a manufacturer name contains this substring, and then all asstes that match it are displayed.
## /LF80/ Search for digital twin
You can use the search bar to search for a Asset. If you enter a value, the Assets are queried for the name and read out. These are then listed as auto-completion under the search bar. The corresponding attachment can be selected there and will then be displayed.

# 7 Module Tests
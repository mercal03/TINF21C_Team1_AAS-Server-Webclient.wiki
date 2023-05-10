# Changelog

| _Version_ | _Date_ | _Author_ | _Comment_ |
| --- | --- | --- | --- |
| 0.1 | 01.11.2022 | S. Helms | Created Document, added structure |
| 0.2 | 04.11.2022 | S. Helms | Product requirements added |
| 0.3 | 06.11.2022 | S. Helms | Product requirements added |
| 0.4 | 03.05.2023 | S. Helms | Added final requirements |
| 0.5 | 3.05.2023 | S. Helms | Added Analysis |

# Table of contents

- [Purpose](#purpose)
- [Product Environment](#product-environment)
- [Use Cases](#use-cases)
  - [\<UC.001\>: Add AAS-Server](#uc001-add-aas-server)
  - [\<UC.002\>: Browse through digital twins](#uc002-browse-through-digital-twins)
  - [\<UC.003\>: Display digital twin](#uc003-display-digital-twin)
  - [\<UC.004\>: Search for digital twin](#uc004-search-for-digital-twin)
  - [\<UC.005\>: Filter for manufacturer](#uc005-filter-for-manufacturer)
  - [\<UC.006\>: Sort by year](#uc006-sort-by-year)
- [Product Requirements](#product-requirements)
  - [/REQ10/ Import Server](#req10-import-server)
  - [/REQ20/ Server validation](#req20-server-validation)
  - [/REQ30/ Error handling](#req30-error-handling)
  - [/REQ40/ Display content in a clear way](#req40-display-content-in-a-clear-way)
  - [/REQ50/ Display digital twin](#req50-display-digital-twin)
  - [/REQ60/ Sort by year](#req60-sort-by-year)
  - [/REQ70/ Filter for manufacturer](#req70-filter-for-manufacturer)
  - [/REQ80/ Search for digital twin](#req80-search-for-digital-twin)
- [Non-functional Requirements](#non-functional-requirements)
  - [/NF10/ GUI](#nf10-gui)
  - [/NF20/ Browser](#nf20-browser)
  - [/NF30/ Efficiency](#nf30-efficiency)
  - [/NF40/ Usability](#nf40-usability)
- [Data Model](#data-model)
  - [/LF10/ Data](#lf10-data)
- [Analysis of Existing Solutions](#analysis-of-existing-solutions)
  - [Admin-shell-io.com](#admin-shell-iocom)
  - [ZVEI Online Demonstrator](#zvei-online-demonstrator)
  - [Demo Digital Twin Stahl](#demo-digital-twin-stahl)

# Purpose

The ultimate end goal of this software shall be that the web-based-interface written in java-script displays the products in a user-friendly and structured way. It should be possible to search for products and filter them. It should also be possible to add new servers.

# Product Environment

The Asset Administration Shell (AAS) is the Standard for modelling digital twins in Industry 4.0. Digital twins are models of so-called assets. Those can be tools, systems and products, etc. The twins shall be as like the existing asset as possible, even if it hasn't even been built before. It should simulate a real asset in every (technical) detail. You can virtually build machines with digital twins or test them in virtual environments before building the machine to test its functionality, usability, etc.

# Use Cases

## \<UC.001\>: Add AAS-Server

| _Use Cases Objective:_ | User wants to add an AAS-Server by inserting the server's URL manually into the webpage. |
| :-- | :-- | 
| _System Boundary:_ | The application itself.|
| _Precondition:_ | The user needs to have the URL to the AAS-Server. The webpage must be open and connected to the Internet. There must not be a currently active AAS-Server. |
| _Postcondition on success:_ | The server's content is displayed on the webpage.|
| _Involved Users:_ | Every end-user of the application.|
| _Triggering Event:_ | When the user presses "Server Menu" on the webpage, the user enters the URL and presses "Add Server".|

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/e41c0c49-4c0d-44dd-af2c-8d3101596300" height=500>

## \<UC.002\>: Browse through digital twins

| _Use Cases Objective:_ | The digital twins are displayed alphabetically sorted on the webpage. The user can scroll through them. |
| :-- | :-- |
| _System Boundary:_ | The application itself |
| _Precondition:_ | The user added a working AAS-Server. |
| _Postcondition on success:_ | The user can browse through all content of the server and find digital twins coincidentally. |
| _Involved Users:_ | Every end-user of the application.|
| _Triggering Event:_ | When the user wants to look through all content of the server without the need to find a specific digital twin.|

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/976c966b-55d5-48a2-b558-d30490b3d07c" height=500>

## \<UC.003\>: Display digital twin

| _Use Cases Objective:_ | User can see the information of a specific digital twin |
| :-- | :-- |
| _System Boundary:_ | The application itself |
| _Precondition:_ | The user added a working AAS-Server. |
| _Postcondition on success:_ | The user can see the information regarding a specific digital twin |
| _Involved Users:_ | Every end-user of the application. |
| _Triggering Event:_ | The user clicks on an entry of a digital twin on the webpage |

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/ef7a978b-878e-4e10-a272-3cd40293eefb" height=500>

## \<UC.004\>: Search for digital twin

| _Use Cases Objective:_ | Search for a specific digital twin by serial number or by free text search. |
| :-- | :-- |
| _System Boundary:_ | The application itself |
| _Precondition:_ | The user added a working AAS-Server. |
| _Postcondition on success:_ | A reduced number of digital twins is displayed on the webpage in the same way it was displayed before the search. |
| _Involved Users:_ | Every end-user of the application. |
| _Triggering Event:_ | The user enters a text in the search bar and presses "search" or Enter and wants to find a specific digital twin. For each letter, a clickable list of corresponding assets is displayed. |

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/478d6dc6-8f7b-4989-9683-7c82e793fc49" height=500>

## \<UC.005\>: Filter for manufacturer

| _Use Cases Objective:_ | Filter all content on the webpage to only show assets of one manufacturer name. |
| :-- | :-- |
| _System Boundary:_ | The application itself. |
| _Precondition:_ | The user added a working AAS-Server. |
| _Postcondition on success:_ | The entries are specified and displayed on the webpage. |
| _Involved Users:_ | Every end-user of the application. |
| _Triggering Event:_ | The user enters wished manufacturer in designated area. |

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/e3530545-d72a-444d-a9b1-91e9138ab2bf" height=500>

## \<UC.006\>: Sort by year

##

| _Use Cases Objective:_ | Sort all content on the webpage to show the newest/oldest assets at the top of the list based on manufacturing year |
| :-- | :-- |
| _System Boundary:_ | The application itself. |
| _Precondition:_ | The user added a working AAS-Server. |
| _Postcondition on success:_ | The entries are sorted and displayed on the webpage and entries without manufacturing year are shown at the end of the list. |
| _Involved Users:_ | Every end-user of the application. |
| _Triggering Event:_ | The user opens the drop-down menu for the year and can choose between the newest and the oldest year. |

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/e03b2583-68bd-4b04-a8a8-b96bca976049" height=500>

# Product Requirements

The following functions should be implemented in the applications.

## /REQ10/ Import Server

The webpage should be able to import a server by its URL and display its content.

| Input Description | Expected Output |
| --- | --- |
| Server URL | JSON containing the AAS data |

## /REQ20/ Server validation

The system shall be able to detect false server-URLs when adding a new server and throw an error to the user.

| Input Description | Expected Output |
| --- | --- |
| Wrong Server URL | Error message |

## /REQ30/ Error handling

The system shall be able to handle errors (no entries found, unexpected errors, false server-URL, …) and throw an error to the user.

| Input Description | Expected Output |
| --- | --- |
| Unexpected Input | Error message |

## /REQ40/ Display content in a clear way

The entries including the digital twins are shown in a clear and readable way as a list one entry under the other.

| Input Description | Expected Output |
| --- | --- |
| Server URL | List of AAS items |

## /REQ50/ Display digital twin

The user should be able to see more information about the digital twin.

| Input Description | Expected Output |
| --- | --- |
| Click on an asset | listed information |

## /REQ60/ Sort by year

The user should be able to sort the displayed assets by manufacturer year.

| Input Description | Expected Output |
| --- | --- |
| Selected sorting direction (oldest/newest first) | Sorted list of AAS items |

## /REQ70/ Filter for manufacturer

The user should be able to filter the assets by manufacturer.

| Input Description | Expected Output |
| --- | --- |
| Manufacturer name | List of AAS items only by the specific manufacturer. |

## /REQ80/ Search for digital twin

The user can search for digital twins by entering the name of the asset.

| Input Description | Expected Output |
| --- | --- |
| Name of asset | List of AAS items with the specific name |

# Non-functional Requirements

This section describes the already known non-functional requirements for the product.

## /NF10/ GUI

The webpage shall display a graphical user interface (GUI) to the user. This GUI must display every function provided to the user in a simple and intuitive way. It will be the only way to interact with the application.

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/bcfe5acd-565b-4a4e-b343-4040430395f3" height=500>

## /NF20/ Browser

The webpage shall work in every Browser supporting the HTML 5 standard.

## /NF30/ Efficiency

The webpage shall add servers and apply filters in the fastest way possible as well as the user being able to find desired results with the lowest possible amount of steps.

## /NF40/ Usability

A user searching a specific product shall find that product as fast as possible, intuitively know how the webpage works and there shall be enough online documentation for new users. No further training or experience is required.

# Data Model

This section describes the data, that should be displayed on the webpage.

## /LF10/ Data

The data displayed in the webpage is delivered through an AAS-Server with REST-Calls. There is no functionality to export data or import other data than an AAS-Server by its URL.

# Analysis of Existing Solutions

## Admin-shell-io.com

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/a5b649e0-4c32-44ed-b028-740ba8d447e6" height=500>

| Strengths | Weaknesses |
| --- | --- |
| The list shows the assets clearly | It quickly becomes confusing due to the many dropdown menus on the website |
|| It is difficult to look for the content and find the right one |

## ZVEI Online Demonstrator

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/da9d04eb-bdb8-4978-8aa7-0125db205b89" height=500><br>
<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/f2ede434-5cde-4ee5-a94f-1f7bbaea1899" height=500>

| Strengths | Weaknesses |
| --- | --- |
| The list shows the assets clearly | There are no names in the asset selection |
| The submodels are clear and structured ||

## [Demo Digital Twin Stahl](https://demo-digital-twin.r-stahl.com/)

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/e37d6d98-d960-4e34-830d-51d25bf92a7c" height=500>

| Strengths | Weaknesses |
| --- | --- |
|| The display of an asset is extremely confusing, nested and unclear because of the many dropdowns and many fields. |
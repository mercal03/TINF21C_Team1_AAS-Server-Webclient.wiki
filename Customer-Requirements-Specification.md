# Changelog

| _Version_ | _Date_ | _Author_ | _Comment_ |
| --- | --- | --- | --- |
| 0.1 | 02.10.2022 | Martin Rittmann | Created, first draft |
| 0.2 | 23.10.2022 | Martin Rittmann | Added Product Usage |
| 0.3 | 02.11.2022 | Martin Rittmann | Added non functional requirements |
| 1.0 | 04.11.2022 | Martin Rittmann | Final draft of the CRS |
| 2.0 | 20.11.2022 | Martin Rittmann | Feedback applied (remove add server from business process and add new figures |
| 2.1 | 10.05.2023 | Martin Rittmann | Small changes, fixed typos, formulations |

# Table of contents

- [Goal](#goal)
- [Product Environment](#product-environment)
- [Product Usage](#product-usage)
  - [Business Processes](#business-processes)
    - [\<BP.001\>: Find digital twin](#bp001-find-digital-twin)
  - [Use Cases](#use-cases)
    - [\<UC.001\>: Add AAS-Server](#uc001-add-aas-server)
    - [\<UC.002\>: Delete AAS-Server](#uc002-delete-aas-server)
    - [\<UC.003\>: Browse through digital twins](#uc003-browse-through-digital-twins)
    - [\<UC.004\>: Display digital twin](#uc004-display-digital-twin)
    - [\<UC.005\>: Search for digital twin](#uc005-search-for-digital-twin)
    - [\<UC.006\>: Filter entries](#uc006-filter-entries)
    - [\<UC.007\>: Sort entries](#uc007-sort-entries)
  - [Requirements](#requirements)
    - [/REQ10/ Import server](#req10-import-server)
    - [/REQ20/ Server validation](#req20-server-validation)
    - [/REQ30/ Error handling](#req30-error-handling)
    - [/REQ40/ Display content in a clear way](#req40-display-content-in-a-clear-way)
    - [/REQ50/ Display digital twin](#req50-display-digital-twin)
    - [/REQ60/ Sort by year](#req60-sort-by-year)
    - [/REQ70/ Filter for manufacturer](#req70-filter-for-manufacturer)
    - [/REQ80/ Search for digital twin](#req80-search-for-digital-twin)
- [Product Data](#product-data)
  - [/LD10/ Data](#ld10-data)
- [Other Product Characteristics](#other-product-characteristics)
    - [/NF10/ Intuitive GUI](#nf10-intuitive-gui)
    - [/NF20/ Browser](#nf20-browser)
    - [/NF30/ Efficiency](#nf30-efficiency)
    - [/NF40/ Usability](#nf40-usability)

# Goal

The goal is to create a React based webpage for Asset Administration Shells (AAS) to provide a clearer presentation of digital twins based on AAS-Servers. The currently existing pages with similar functions provide a more technical view of digital twins and are therefore not user friendly. This webpage shall provide an easier way to browse and find digital twins with adding own AAS-Servers and search/filter functionalities. The frontend shall be designed in an intuitive way with reduced information, which could distract the user. The more specific and possibly confusing content shall only be delivered on request.

# Product Environment

The Asset Administration Shell (AAS) is the Standard for modelling digital twins in Industry 4.0. Digital twins are models of so-called assets. Those can be tools, systems and products, etc. The twins shall be as similar to the really existing asset as possible, even if it hasn't even been built before. It should simulate a real asset in every (technical) detail. You can virtually build machines with digital twins or test them in virtual environments before building the machine to test its functionality, usability, etc.

# Product Usage

The following business processes, use cases and features shall be supported by the system.

## Business Processes

### \<BP.001\>: Find digital twin

| Triggering Event: | The user wants to find a digital twin in an AAS-Server |
| --- | --- |
| Result: | The user can search, filter or browse through the digital twins shown on the webpage and receive further information at will. |
| Involved Roles: | User |

###

## Use Cases
<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/fc90d461-aab9-446b-980f-a5ef080090f6" height=300>

### \<UC.001\>: Add AAS-Server
<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/003b0259-6705-4efa-8c9a-f456938f1c69" height=300>

| Related Business Process: | \<BP.001\>: Find digital twin |
| --- | --- |
| Use Cases Objective: | User wants to add an AAS-Server by inserting the server's URL manually into the webpage. |
| System Boundary: | The application itself. |
| Precondition: | The user needs to have the URL to the AAS-Server.
 The webpage must be open and connected to the Internet. There must not be a currently active AAS-Server. If so, delete it before adding a new one. |
| Postcondition on success: | The server's content is displayed on the webpage. |
| Involved Users: | Every end-user of the application. |
| Triggering Event: | When the user presses "new AAS-Server" on the webpage, enters the URL and presses "Save". |

### \<UC.002\>: Delete AAS-Server

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/a686133a-5c45-4353-b785-09ae5f53a208" height=300>

| Related Business Process: | \<BP.001\>: Find digital twin |
| --- | --- |
| Use Cases Objective: | Deleting a prior added AAS-Server and its content from the webpage. |
| System Boundary: | The application itself. |
| Precondition: | An AAS-Server has been added before. |
| Postcondition on success: | No content of the deleted server is displayed anymore. |
| Involved Users: | Every end-user of the application. |
| Triggering Event: | When the user presses "delete AAS-Server". |

### \<UC.003\>: Browse through digital twins

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/46eee0e4-c24a-4307-b874-a710463128a6" height=300>

| Related Business Process: | \<BP.001\>: Find digital twin |
| --- | --- |
| Use Cases Objective: | The digital twins are displayed alphabetically sorted on the webpage. The user can scroll through them. |
| System Boundary: | The application itself |
| Precondition: | The user added a working AAS-Server. |
| Postcondition on success: | The user can browse through all content of the server and find digital twins coincidentally. |
| Involved Users: | Every end-user of the application. |
| Triggering Event: | When the user wants to look through all content of the server without the need to find a specific digital twin. |

###

### \<UC.004\>: Display digital twin

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/d68b74a4-fd6f-4550-bcc6-2125c497d1fc" height=300>

| Related Business Process: | \<BP.001\>: Find digital twin |
| --- | --- |
| Use Cases Objective: | User can see the information of a specific digital twin |
| System Boundary: | The application itself |
| Precondition: | The user added a working AAS-Server. |
| Postcondition on success: | The user can see the information regarding a specific digital twin |
| Involved Users: | Every end-user of the application. |
| Triggering Event: | The user expands an entry of a digital twin on the webpage |

### \<UC.005\>: Search for digital twin

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/b7957541-6ce4-45d1-95a3-c0a6c79f4f90" height=300>

| Related Business Process: | \<BP.001\>: Find digital twin |
| --- | --- |
| Use Cases Objective: | Search for a specific digital twin by serial number or by free text search. |
| System Boundary: | The application itself |
| Precondition: | The user added a working AAS-Server. |
| Postcondition on success: | A reduced number of digital twins is displayed on the webpage in the same way it was displayed before the search. |
| Involved Users: | Every end-user of the application. |
| Triggering Event: | The user enters a text in the search bar and presses "search" or Enter and wants to find a specific digital twin. |

### \<UC.006\>: Filter entries

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/20584b87-b1ff-43c0-b166-bc946e43b45e" height=300>

| Related Business Process: | \<BP.001\>: Find digital twin |
| --- | --- |
| Use Cases Objective: | Filter all content on the webpage to only show assets of one manufacturer name. |
| System Boundary: | The application itself. |
| Precondition: | The user added a working AAS-Server. |
| Postcondition on success: | The entries are specified and displayed on the webpage. |
| Involved Users: | Every end-user of the application. |
| Triggering Event: | The user enters wished filtering criteria in designated area. |

### \<UC.007\>: Sort entries

<img src="https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/67066312/6bbbfd63-2ceb-4809-a104-4a4c80b34813" height=300>

| _Related Business Process:_ | _\<BP.00_1_\>: Find digital twin_ |
| --- | --- |
| _Use Cases Objective:_ | _Filter all content on the webpage to show the newest/oldest assets at the top of the list based on manufacturing year_ |
| _System Boundary:_ | _The application itself._ |
| _Precondition:_ | _The user added a working AAS-Server._ |
| _Postcondition on success:_ | _The entries are sorted and displayed on the webpage._ |
| _Involved Users:_ | _Every end-user of the application._ |
| _Triggering Event:_ | _The user enters wished sorting criteria in designated area._ |

## Requirements

### /REQ10/ Import server

The webpage should be able to import a server by its URL and display its content.

### /REQ20/ Server validation

The system shall be able to detect false server-URLs when adding a new server and throw an error to the user.

### /REQ30/ Error handling

The system shall be able to handle errors (no entries found, unexpected errors, false server-ULR, ...)

and throw an error to the user.

### /REQ40/ Display content in a clear way

The entries including the digital twins are shown in a clear and readable way as a list one entry under the other while more information can be seen when clicking on the asset.

### /REQ50/ Display digital twin

The user should be able to see more information about the digital twin.

### /REQ60/ Sort by year

The user should be able to sort the displayed assets by manufacturing year.

### /REQ70/ Filter for manufacturer

The user should be able to filter the assets by manufacturer.

### /REQ80/ Search for digital twin

The user should be able to search for digital twins by entering the name of the asset.

# Product Data

## /LD10/ Data

The data displayed in the webpage is delivered through an AAS-Server with REST-Calls. There is no functionality to export data or import other data than an AAS-Server by its URL.

# Other Product Characteristics

This section describes the already known non-functional requirements for the product.

### /NF10/ Intuitive GUI

The webpage shall display a graphical user interface (GUI) to the user. This GUI must display every function provided to the user in a simple and intuitive way. It will be the only way to interact with the application.

### /NF20/ Browser

The webpage shall work in every Browser supporting the HTML 5 standard.

### /NF30/ Efficiency

The webpage shall add servers and apply filters in the fastest way possible as well as the user being able to find desired results with the lowest possible amount of steps.

### /NF40/ Usability

A user searching a specific product shall find that product as fast as possible, intuitively know how the webpage works and there shall be enough online documentation for new users. No further training or experience is required.
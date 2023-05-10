# Changelog

| _Version_ | _Date_ | _Author_ | _Comment_ |
| --- | --- | --- | --- |
| 0.1 | 27.04.2023 | Anja Niedermeier | Created, set up basic structure |
| 0.3 | 28.04.2023 | Anja Niedermeier | Add Introduction and Test Strategy |
| 1.0 | 03.05.2023 | Anja Niedermeier | Add test cases and finalize document |
| 1.1 | 09.05.2023 | Anja Niedermeier | Rename requirements, final adjustments |

# Table of contents
- [1 Introduction](#1-introduction)
  * [1.1 Scope](#11-scope)
  * [1.2 Definitions](#12-definitions)
  * [1.3 Product names and attributes](#13-product-names-and-attributes)
- [2 Features](#2-features)
- [3 Overall strategy and approach](#3-overall-strategy-and-approach)
  * [3.1 Testing strategy](#31-testing-strategy)
  * [3.2 System testing entrance criteria](#32-system-testing-entrance-criteria)
  * [3.3 Test Preparation](#33-test-preparation)
  * [3.4 Testing Types](#34-testing-types)
    + [3.4.1 Usability Testing](#341-usability-testing)
    + [3.4.2 Functional Testing](#342-functional-testing)
  * [3.5 Suspension Criteria and Resumption Requirements](#35-suspension-criteria-and-resumption-requirements)
    + [3.5.1 Suspension Criteria](#351-suspension-criteria)
    + [3.5.2 Resumption Requirements](#352-resumption-requirements)
- [4 Test Equipment](#4-test-equipment)
- [5 Test data](#5-test-data)
- [6 Test specifications](#6-test-specifications)
  * [6.1 Naming conventions](#61-naming-conventions)
  * [6.2 Test suite \<TS-SERVER\>](#62-test-suite-ts-server)
    + [6.2.1 Test case \<TC-SERVER-IMPORT-001\>](#621-test-case-tc-server-import-001)
    + [6.2.2 Test case \<TC-SERVER-SWITCH-002\>](#622-test-case-tc-server-switch-002)
    + [6.2.3 Test case \<TC-SERVER-LOAD-003\>](#623-test-case-tc-server-load-003)
  * [6.3 Test suite \<TS-ASSET\>](#63-test-suite-ts-asset)
    + [6.3.1 Test case \<TC-ASSET-BROWSE-001\>](#631-test-case-tc-asset-browse-001)
    + [6.3.2 Test case \<TC-ASSET-SEARCH-002\>](#632-test-case-tc-asset-search-002)
    + [6.3.3 Test case \<TC-ASSET-FILTER-003\>](#633-test-case-tc-asset-filter-003)
    + [6.3.4 Test case \<TC-ASSET-SORT-004\>](#634-test-case-tc-asset-sort-004)

# 1 Introduction

This document specifies the testing approach and procedures for the software application "TINF21C\_Team1\_AAS-Server-Webclient". Its purpose is to verify the functionality and reliability of the project before it is finalized.

The AAS-Webclient is a web-based tool that allows users to add AAS-Servers and then view their contents, as well as filter and search for specific assets, all while providing a human-oriented graphic interface. The tests which are outlined in this document will be conducted using manual testing methods. Based on this test plan, the System Test Report (STR) will be created that will provide all the results of the performed tests.

This test plan provides an overview of the system test, including the features that are to be tested, the testing strategy and approach, the required testing equipment and the different test suites and test cases

## 1.1 Scope

This STP will verify whether the mentioned software performs well on all the requirements and functionalities that have been described by the SRS (System Requirement Specification).

## 1.2 Definitions

**STP** System Test Plan  
**TS** Test Suite  
**TC** Test Case  

## 1.3 Product names and attributes

The following test object will be examined:

| **Ref.-Id** | **Product Number** | **Product Name** | **Product Description** |
| --- | --- | --- | --- |
| 1 | Build v0.9 (commit 9a21d27) | AAS-Webclient | User friendly web-tool for displaying AAS-Servers and its contents while providing filter and search functionalities |

# 2 Features

The following requirements must be verified through the testing process. The table below shows the mapping between the requirements from the SRS and the according Test suites or Test cases.

| Requirement ID | Functionality | Priority | Test suite ID |
| --- | --- | --- | --- |
| REQ10: Import Server | Import a server by its URL and display its content | A | TC-SERVER-IMPORT-001, TC-SERVER-SWITCH-002, TC-SERVER-LOAD-003 |
| REQ20: Server Validation | Detect false server-URLs and throw errors | A | TC-SERVER-IMPORT-001 |
| REQ30: Error Handling | Handle and report errors like no entries found, unexpected errors, etc. | B | TC-SERVER-IMPORT-001, TC-SERVER-SWITCH-002, TC-SERVER-LOAD-003, TC-ASSET-SEARCH-002 |
| REQ40: Display content in a clear way | Display all contents in a clear and readable way | A | TC-ASSET-BROWSE-001, TC-SERVER-IMPORT |
| REQ50: Display digital twin | Display more detailed information about individual assets/digital twins | A | TC-ASSET-BROWSE-001 |
| REQ60: Sort by year | Sort the displayed assets by manufacturer year | A | TC-ASSET-SORT-004 |
| REQ70: Filter for manufacturer | Filter the displayed assets by manufacturer | A | TC-ASSET-FILTER-003 |
| REQ80: Search for digital twin | Search for asset/digital twin by name | A | TC-ASSET-SEARCH-002 |

# 3 Overall strategy and approach

## 3.1 Testing strategy

The test cases will be based on the requirements specified in the SRS. For more information about those, refer to chapter 2: Features. Each requirement must be covered by at least one test case. Where it makes sense, equivalence classes will be used to improve the efficiency and coverage of the conducted tests. The limits of possible inputs will also be tested.

## 3.2 System testing entrance criteria

In order to start system testing, the software has to be signed off as ready by the development team.

## 3.3 Test Preparation

Two main application cases can be identified: server management, and asset exploration.

Server management is about being able to add AAS-Servers to the application which are then used to fetch data. Those servers should also be able to be switched out as needed. The system should be able to detect false server-URLs and throw an error, whenever a server cannot be reached. It should be ensured, that all assets within the server are actually loaded.

Asset exploration involves all steps that involve browsing through the assets that appear as soon as the server has connected successfully. The user should then be able to scroll through the list of assets and see their names as well as a preview image. If needed, the user should also be able to search for assets by their name, filter for specific manufacturers and sort the assets by year. The user should be able to select a certain asset by clicking on it and then see a detailed view with all information that is available about it. This should also include all the sub-models.

## 3.4 Testing Types

### 3.4.1 Usability Testing

User interface, cosmetic presentation and content will be tested for accuracy and general usability. The goal of usability testing is to ensure consistent and appropriate access and navigation to the different functionalities of the application.

### 3.4.2 Functional Testing

The goal of functional testing is to ensure that all requirements and functions that were specified in the SRS are working accordingly to the expectations. This refers to functional requirements, business goals or conditions as well as other requests that were coming into scope throughout the course of this project (like resolutions of issues, change requests or feedback)

## 3.5 Suspension Criteria and Resumption Requirements

This section will specify the criteria that will be used to suspend all or a portion of the testing activities on the items associated with this test plan.

### 3.5.1 Suspension Criteria

Testing will be suspended if an incident is found that does not allow further testing of the application. If testing is stopped and changes are made to the frontend or backend, they will be paused until the test manager decides that the resumption requirements are met

### 3.5.2 Resumption Requirements

Resumption of testing will be possible when the functionality that caused the suspension of testing has been fixed and retested successfully. In this case the whole system test plan is re-executed to ensure that the bug-fixing did not cause any other problems.

# 4 Test Equipment

The following prerequisites are required for testing:

- A computer with a browser supporting the HTML5 standards
- A working internet connection

# 5 Test data

All the data for the application is provided by AAS-Servers through REST- calls. This will be also the fact for the test conduction. The only input that is to be made by the user is therefore a valid AAS-Server URL. The following table TD-001 will provide some valid and invalid URLs that will be used for testing.

| **Test data:** | TD-001 ||
| --- | --- |---|
| **Dataset** | **URL** | **Expected Result** |
| **1** | [https://ccae4836-001e-48c2-a4f9-235554f9400b.ma.bw-cloud-instance.org/](https://ccae4836-001e-48c2-a4f9-235554f9400b.ma.bw-cloud-instance.org/) | PASS |
| **2** | [http://aas.murrelektronik.com:4001/aas/](http://aas.murrelektronik.com:4001/aas/) | PASS |
| **3** | [https://www.dhbw-stuttgart.de/](https://www.dhbw-stuttgart.de/) | FAIL |

Furthermore, for the tests concerning the asset exploration, the Server-URL and results that can be seen in TD-002 and TD-003 are used.

| **Test data:** | TD-002 ||
| --- | --- | --- |
| **Dataset** | **URL** | **Expected Result** |
| **1** | [https://ccae4836-001e-48c2-a4f9-235554f9400b.ma.bw-cloud-instance.org/](https://ccae4836-001e-48c2-a4f9-235554f9400b.ma.bw-cloud-instance.org/) | [REGISTRY,<br>Norgren\_B84G\_4GK\_AP3\_RME,<br>Norgren\_ISOLine\_PRA\_802032\_M\_100,<br>ARGO-HYTOS Filter Element EXAPOR MAX3,<br>ARGO\_HYTOS\_Return\_Filter\_ES075,<br>Parker\_D1FPE50MB9NB0\_ISDE8HU,<br>Parker\_HMI-2203250342054\_HGDK8HU,<br>Parker\_PV046R2L1T1NMMC\_JU64L8HZ,<br>AAS\_Type\_CD55B20\_50,<br>AAS\_Type\_JSY205220,<br>AAS\_Demo\_4WRPEH6,<br>AAS\_Demo\_CytroPac,<br>AAS\_R412026837,<br>AAS\_R481712899,<br>AAS\_Type\_SPAU-P10R-T-G18M-L-PNLK-PNVBA-M8D,<br>AAS\_Type\_VUVS-L25-M52-AD-G14-F8-1C1,<br>AAS\_Type\_DSBC-63-125-PPVA-N3,<br>ExampleMotor] |

| **Test data:** | TD-003 |||
| --- | -------- |---|---|
| **URL** | [https://ccae4836-001e-48c2-a4f9-235554f9400b.ma.bw-cloud-instance.org/](https://ccae4836-001e-48c2-a4f9-235554f9400b.ma.bw-cloud-instance.org/) |||
| **Dataset** | **Equivalence class** | **Search strings** | **Expected Result** |
| **1** | String at beginning of asset | "aas" | [AAS\_Type\_CD55B20\_50,<br>AAS\_Type\_JSY205220,<br>AAS\_Demo\_4WRPEH6,<br>AAS\_Demo\_CytroPac,<br>AAS\_R412026837,<br>AAS\_R481712899,<br>AAS\_Type\_SPAU-P10R-T-G18M-L-PNLK-PNVBA-M8D,<br>AAS\_Type\_VUVS-L25-M52-AD-G14-F8-1C1,<br>AAS\_Type\_DSBC-63-125-PPVA-N3] |
| **2** | Substring in the middle of asset | "filter" | [ARGO-HYTOS Filter Element EXAPOR MAX3,<br>ARGO\_HYTOS\_Return\_Filter\_ES075] |
| **3** | Numbers | "7" | [ARGO\_HYTOS\_Return\_Filter\_ES075,<br>AAS\_R412026837,<br>AAS\_R481712899]|
| **4** | Special Characters | "-" | [ARGO-HYTOS Filter Element EXAPOR MAX3,<br>Parker\_HMI-2203250342054\_HGDK8HU,<br>AAS\_Type\_SPAU-P10R-T-G18M-L-PNLK-PNVBA-M8D,<br>AAS\_Type\_VUVS-L25-M52-AD-G14-F8-1C1,<br>AAS\_Type\_DSBC-63-125-PPVA-N3] |
| **5** | Exact name of asset | "ARGO-HYTOS Filter Element EXAPOR MAX3" | [ARGO-HYTOS Filter Element EXAPOR MAX3] |
| **6** | Search string with no results | "abcd" | [] + Error warning |
| **7** | Empty string | "" | \*All assets\* (compare TD-002, dataset 1, expected result) |

# 6 Test specifications

## 6.1 Naming conventions

Testcases and test suites will be named after the following structure:

**Test suite** = TS- **TSFUNC**  
**Test case** = TC- **TSFUNC** - **TCFUNC** - **SEQNR**  
**TSFUNC** = Abbreviation for the related test suite  
**TCFUNC** = Abbreviation for the related requirement  
**SEQNR** = sequential numbering of testcase within test suite (001)  

## 6.2 Test suite \<TS-SERVER\>

### 6.2.1 Test case \<TC-SERVER-IMPORT-001\>

| **Testcase** ||
| --- | --- |
| **ID:** | TC-SERVER-IMPORT-001 |
| **Name:** | Import server by URL |
| **Req.-ID:** | REQ10, REQ20, REQ30, REQ40 |
| **Description:** | The test case verifies the correct functionality of the import of an AAS-server by its URL. It verifies the display of an error message in case the given URL is incorrect.The test case uses the test data from table TD-001.The test set up consists of a computer, with an active internet connection and a working browser. |

| **Test steps** |||
| --- | --- | --- |
| **Step** | **Action** | **Expected Result** |
| **1** | Click on the button "Server Menu" in the upper right corner | Dropdown server menu opens, providing an input field for a server URL as well as some predefined AAS-server URLs |
| **2** | Click on one of the predefined Server URLs | The selected URL is displayed as the current server and its assets are loaded on the left side of the screen (names and preview images) |
| **3** | Click into the text input field for the Server URL and type in the URLs specified in TD-001 | URLs that are marked with as "PASS" are loaded as the current server and their assets are loaded on the left side of the screen. URLs that are marked as "FAIL" produce an error message. |

### 6.2.2 Test case \<TC-SERVER-SWITCH-002\>

| **Testcase** ||
| --- | --- |
| **ID:** | TC-SERVER-SWITCH-002 |
| **Name:** | Switch out servers |
| **Req.-ID:** | REQ10, REQ30 |
| **Description:** | The test case verifies the correct functionality of switching out a currently used server with another one. It verifies the display of an error message in case the given URL is incorrect.The test case uses the predefined server-URLs that are already provided within the application itself as test data.The test set up consists of a computer, with an active internet connection and a working browser. |

| **Test steps** |||
| --- | --- | --- |
| **Step** | **Action** | **Expected Result** |
| **1** | Click on the button "Server Menu" in the upper right corner | Dropdown server menu opens, providing an input field for a server URL as well as some predefined AAS-server URLs |
| **2** | Click on one of the predefined Server-URLs | The selected URL is displayed as the current server and its assets are loaded on the left side of the screen (names and preview images) |
| **3** | Click on a different predefined Server-URL | The current server information in the top right corner switches to the newly selected server. The assets of the old server disappear from the left side of the window and only the assets of the new URL are displayed. |

### 6.2.3 Test case \<TC-SERVER-LOAD-003\>

| **Testcase** ||
| --- | --- |
| **ID:** | TC-SERVER-LOAD-003 |
| **Name:** | Display all assets of server |
| **Req.-ID:** | REQ10, REQ30 |
| **Description:** | The test case verifies the correct functionality of displaying all assets which are contained in the currently used server. The test case uses the server-URL specified in TD-002The test set up consists of a computer, with an active internet connection and a working browser. |

| **Test steps** |||
| --- | --- | --- |
| **Step** | **Action** | **Expected Result** |
| **1** | Click on the button "Server Menu" in the upper right corner | Dropdown server menu opens, providing an input field for a server URL as well as some predefined AAS-server URLs |
| **2** | Click on the text input field for the server URL and type in the server-URL specified in TD-002. Then click on the "Add Server" button | The selected URL is displayed as the current server and its assets are loaded on the left side of the screen. (names and preview images) The exact same assets that are specified as expected results in TD-002 are displayed. |

## 6.3 Test suite \<TS-ASSET\>

### 6.3.1 Test case \<TC-ASSET-BROWSE-001\>

| **Testcase** ||
| --- | --- |
| **ID:** | TC-ASSET-BROWSE-001 |
| **Name:** | Browse through different assets |
| **Req.-ID:** | REQ40, REQ50 |
| **Description:** | The test case verifies the correct functionality of selecting one of the displayed assets to see more information about it.The test set up consists of a computer, with an active internet connection and a working browser. Additionally, the application must already have a working connection to an AAS-Server, meaning that its different assets are already loaded on to the left side of the screen. |

| **Test steps** |||
| --- | --- | --- |
| **Step** | **Action** | **Expected Result** |
| **1** | Move cursor to the left side of the screen onto the asset view and start scrolling up and down | The asset view scrolls up and down and reveals all assets that are available. |
| **2** | Click on one of the assets | The space on the right side fills up with a more detailed view of the selected asset, providing an image (if available), its name, as well as information about all the sub models, which can be expanded and collapsed. |
| **3** | Click on a different asset | The information about the old asset is replaced by the detailed view about the new asset. All information is replaced. |

### 6.3.2 Test case \<TC-ASSET-SEARCH-002\>

| **Testcase** ||
| --- | --- |
| **ID:** | TC-ASSET-SEARCH-002 |
| **Name:** | Search for asset by name |
| **Req.-ID:** | REQ80, REQ30 |
| **Description:** | The test case verifies the correct functionality of searching for specific assets by their name or by a substring of their name.For testing, the inputs and expected results from the TD-003 table are used. As not all possible search inputs can be tested, those are categorized by several equivalence classes that are supposed to cover and represent all major groups of input possibilities.The test set up consists of a computer, with an active internet connection and a working browser. Additionally, the application must already have a working connection to an AAS-Server, meaning that its different assets are already loaded on to the left side of the screen. In this case the server URL provided in TD-003 must be used to verify all the results. |

| **Test steps** |||
| --- | --- | --- |
| **Step** | **Action** | **Expected Result** |
| **1** | Click on the search text input field within the filter bar above the assets and start typing in a name. | Below the search field an autocomplete field appears with all assets that start with the same characters as the input. |
| **2** | Select one of the autocomplete suggestions | All assets except the chosen one disappear. |
| **3** | Click on the cross next to the search input field | The search field is empty and all assets are displayed again. |
| **4** | Click on the search text input field again | / |
| **5** | Type in the different search strings that are provided in TD-003 and click on the search icon | The assets that are specified in the expected results section of TD-003 for each input string are displayed. In case of an error, next to the search field, a error message appears. |

### 6.3.3 Test case \<TC-ASSET-FILTER-003\>

| **Testcase** ||
| --- | --- |
| **ID:** | TC-ASSET-FILTER-003 |
| **Name:** | Filter for asset by manufacturer name |
| **Req.-ID:** | REQ70 |
| **Description:** | The test case verifies the correct functionality of filtering for specific assets by the name of their manufacturer.The test set up consists of a computer, with an active internet connection and a working browser. Additionally, the application must already have a working connection to an AAS-Server, meaning that its different assets are already loaded on to the left side of the screen. |

| **Test steps** |||
| --- | --- | --- |
| **Step** | **Action** | **Expected Result** |
| **1** | Click on the manufacturer button within the filter bar above the assets | A drop-down menu appears with all the manufacturers that can be found in the assets of the connected server. |
| **2** | Select one of the drop-down options | All assets are displayed that are from the selected manufacturer. |
| **3** | Click on the cross next to the search input field | All assets are displayed again. |

### 6.3.4 Test case \<TC-ASSET-SORT-004\>

| **Testcase** ||
| --- | --- |
| **ID:** | TC-ASSET-SORT-004 |
| **Name:** | Sort assets by their manufacturing year |
| **Req.-ID:** | REQ60 |
| **Description:** | The test case verifies the correct functionality of sorting the assets by the year of their manufacturing.The test set up consists of a computer, with an active internet connection and a working browser. Additionally, the application must already have a working connection to an AAS-Server, meaning that its different assets are already loaded on to the left side of the screen. |

| **Test steps** |||
| --- | --- | --- |
| **Step** | **Action** | **Expected Result** |
| **1** | Click on the "Year" - button within the filter bar above the assets | A drop-down menu appears with the options "oldest first" and "newest first" |
| **2** | Select the option "oldest first" | All assets are sorted from oldest to newest asset |
| **3** | Select the option "newest first" | All assets are sorted from newest to oldest now |
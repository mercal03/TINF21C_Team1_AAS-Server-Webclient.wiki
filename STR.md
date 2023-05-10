|  |  |  |  |
| --- | --- | --- | --- |
| Test case |  |  |  |
| ID: |  |  |  |
| Name: |  |  |  |
| Req.-ID: |  |  |  |
| Description: |  |  |  |
| Test steps |  |  |  |
| Step | Action | Expected result | Actual result |
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |
| Test Data |  |  |  |
| ID: |  |  |  |
| Dataset | URL | Expected result | Actual result |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

# Changelog

| _Version_ | _Date_ | _Author_ | _Comment_ |
| --- | --- | --- | --- |
| 1.0 | 10.05.2023 | Tom Engelmann | Created User manual |

# System Test Report

TINF21C, Software Engineering I

Practical project 2022/23

Project

AAS-Webclient


Customer

Markus Rentschler, Christian Holder

Rotebühlplatz 41, 70178 Stuttgart


Supplier

Project Leader: Samara Dominik ([inf21001@lehre.dhbw-stuttgart.de](mailto:inf21001@lehre.dhbw-stuttgart.de))


Product Manager: Martin Rittmann ([inf21157@lehre.dhbw-stuttgart.de](mailto:inf21157@lehre.dhbw-stuttgart.de))


System Architect: Marcel Hintze ([inf21056@lehre.dhbw-stuttgart.de](mailto:inf21056@lehre.dhbw-stuttgart.de))


Test-Manager: Anja Niedermeier ([inf21097@lehre.dhbw-stuttgart.de](mailto:inf21097@lehre.dhbw-stuttgart.de))


Developer: Severin Helms ([21047@lehre.dhbw-stuttgart.de](mailto:21047@lehre.dhbw-stuttgart.de))


Technical Documentation: Tom Engelmann ([inf21010@lehre.dhbw-stuttgart.de](mailto:inf21010@lehre.dhbw-stuttgart.de))

| _Version_ | _Date_ | _Author_ | _Comment_ |
| --- | --- | --- | --- |
| 0v1 | 04.05.2023 | Tom Engelmann | Creation and basic setup |
| 0v2 | 06.05.2023 | Tom Engelmann | Layouting |
| 1v0 | 10.05.2023 | Tom Engelmann | Testing |


# Table of contents
- [1 Quick start](#1-Quick-start)
- [2 Setup](#2-Setup)
- [3 AAS web-tool](#3-AAS-web-tool)
  * [3.1 Server Menu](#31-Server-Menu)
  * [3.2 Filter Menu](#32-Filter-Menu)
  * [3.3 Asset View](#33-Asset-View)

# 1.	Scope
The System Test Report (STR) records the outcomes of tests that originated from the System Test Plan (STP). It comprises the test cases outlined in the STP, along with their corresponding results obtained from carrying out the test plan. 

#2.	Definitions
TC	Test case
TS	Test suite
STP	System test plan
TD	Test data

# 3.	Test objects
The following test object will be examined:
| _Ref.-Id_ | _Product Number_ | _Product Name_ | _Product Description_ |
| --- | --- | --- | --- |
| 1 | Build v1.0 (commit d5094d5) | AAS-Webclient | User friendly web-tool for displaying AAS-Servers and its contents while providing filter and search functionalities |

# 4.	Test cases
## 4.1.	Test suite <TS-Server>
### 4.1.1.	<TC-Server-Import-001> (Import server by URL)

|  |  |  |  |
| --- | --- | --- | --- |
| Test case |  |  |  |
| ID: | TC-SERVER-IMPORT-001 |  |  |
| Name: | Import server by URL |  |  |
| Req.-ID: | REQ10, REQ20, REQ30, REQ40 |  |  |
| Description: | The test case verifies the correct functionality of the import of an AAS-server by its URL. It verifies the display of an error message in case the given URL is incorrect. The test case uses the test data from table TD-001. The test set up consists of a computer, with an active internet connection and a working browser. |  |  |
| Test steps |  |  |  |
| Step | Action | Expected result | Actual result |
| 1 | Click on the button “Server Menu” in the upper right corner | Dropdown server menu opens, providing an input field for a server URL as well as some predefined AAS-server URLs | The dropdown server menu is opening, it provides an input field for a server URL and four predefined AAS-server URLs |
| 2 | Click on one of the predefined Server URLs | The selected URL is displayed as the current server and its assets are loaded on the left side of the screen (names and preview images) | The current server is displayed after selection and its assets are shown on the left side with names and preview images |
| 3 | Click into the text input field for the Server URL and type in the URLs specified in TD-001 | URLs that are marked with as “PASS” are loaded as the current server and their assets are loaded on the left side of the screen. URLs that are marked as “FAIL” produce an error message. | After input of the URLs listed in TD-001 the expected results were equivalent to the actual results |
| Test Data |  |  |  |
| ID: | TD-001 |  |  |
| Dataset | URL | Expected result | Actual result |
| 1 | https://ccae4836-001e-48c2-a4f9-235554f9400b.ma.bw-cloud-instance.org/   | PASS | PASS |
| 2 | http://aas.murrelektronik.com:4001/aas/  | PASS | PASS |
| 3 | https://www.dhbw-stuttgart.de/   | FAIL | FAIL |

# Changelog

| _Version_ | _Date_ | _Author_ | _Comment_ |
| --- | --- | --- | --- |
| 1.0 | 10.05.2023 | Tom Engelmann | Created User manual |

# User Manual

# Table of contents
- [1 Quick start](#1-Quick-start)
- [2 Setup](#2-Setup)
- [3 AAS web-tool](#3-AAS-web-tool)
  * [3.1 Server Menu](#31-Server-Menu)
  * [3.2 Filter Menu](#32-Filter-Menu)
  * [3.3 Asset View](#33-Asset-View)

## AAS Webclient

## 1.	Quick start

The AAS Server webclient is an user-friendly web-tool for displaying AAS-Servers and its contents while providing filter and search functionalities.
For a quick start access the following URL https://mercal03.github.io/TINF21C_Team1_AAS-Server-Webclient/.

## 2.	Setup
To access this the full functionalities of the web-tool, you will need a basic web browser such as Google Chrome, Microsoft Edge, or any other modern web browser. Make sure that your browser is updated to the latest version to ensure optimal performance and compatibility with the web-tool. If you are unsure which browser to use or how to update it, please consult the documentation provided by your browser's manufacturer.
Additionally you have to install the plugin „Moesif Origin & CORS Changer“ which allows you to send cross-domain requests without receiving Cross Origin Errors.

| _Software_ | _Browser_ | _Link_ |
| --- | --- | --- |
|Moesif Origin & CORS Changer|Google Chrome|https://chrome.google.com/webstore/detail/moesif-origin-cors-change/digfbfaphojjndkpccljibejjbppifbc|
|Moesif Origin & CORS Changer|Mozilla Firefox|https://addons.mozilla.org/de/firefox/addon/moesif-origin-cors-changer1/|
|Allow CORS: Access-Control-Allow-Origin|Microsoft Edge|https://microsoftedge.microsoft.com/addons/detail/allow-cors-accesscontro/bhjepjpgngghppolkjdhckmnfphffdag?refid=bingshortanswers|

After installing the plugin make sure to turn it on while using the web-tool and afterwards turn it off again for security reasons.

![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/ecec7b5a-7b98-4fdc-9a68-5982e42b77ae)

## 3.	AAS web-tool

When entering you will be greeted by the following home page:
![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/6838e0e7-ff13-4fc3-870b-c5ef89997ddd)

The page and its elements can be seperated in the following parts:

![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/4819ad48-654e-491c-90c6-d798d250ca23)

Part 1: Server Menu

Part 2: Filter Menu

Part 3: Asset View

### 3.1.	Server Menu

In the server menu you can import AAS-servers by their URLs or choose from the four predefined options :
![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/26fde737-2b6a-44ba-8264-644aed9c25c7)

To import an AAS-server add the corresponding URL into the text input field in the server menu dropdown and hit the „Add Server“-button.
Next to the „Server Menu“-button will the current server be displayed.

### 3.2.	Filter Menu

The web-tool allows for filtering for specific assets by the name of their manufacturer, manufacturing year or by their name.
To filter for a manufacturer, select the „Manufacturer“-dropdown and choose one of the manufacturers or enter one in the text input field and hit the „Search“-button to start filtering:
![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/3f3974d2-b421-4e87-9c04-e5abfbc88b1d)

To filter by the manufacturing year, select the „Year“-dropdown and choose between „oldest first“, which shows the oldest first and the newest last, or „newest first“, which shows the newest first and the oldest last:
![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/8b4f590b-24b4-4657-bac1-f09c7216a53f)

To filter by the asset name use the the text input field on the very right of the filter menu and start typing the asset name. The webtool will start suggesting assets depending on your input:
![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/6067026e-f9b6-4511-bacf-510fe7b90ee9)

### 3.3.	Asset View

After choosing your server and what assets you want to see, you will be able to see them right below in the asset view:
![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/3459bc37-6d87-4e4c-b810-0aad48898d60)

On the very left you will always have a preview of all the assets available after importing an AAS-server and after filtering (if wanted). From the preview you can select any asset you want to see the details of, which will be displayed on the right half:

![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/fd963c07-f4e3-4dc4-ba37-61a125563f6a)

![image](https://github.com/mercal03/TINF21C_Team1_AAS-Server-Webclient/assets/96551244/ed0da1bf-8b55-4ae3-a381-301c33474416)





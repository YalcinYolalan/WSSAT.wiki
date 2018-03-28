**USAGE OF WSSAT**
## 1) Scanning SOAP Web Service(s)

•	User clicks the “**Select WSDL List File**” button and selects the WSDL list file. WSDL list file contains WSDL urls and basic authentication username and password separated with "|" symbol. "#" symbol indicates comment out the line.

Sample WSDL File:

![Sample WSDL List File](https://github.com/YalcinYolalan/WSSAT/blob/master/images/WSDLListFile.png?raw=true)

File Selection Screen:

![WSSAT - First Screen](https://github.com/YalcinYolalan/WSSAT/blob/master/images/FileSelectionScreen.png?raw=true)

•	User clicks the “**Scan SOAP Service(s)**” button to starts the scan process. By default, both static, dynamic and information disclosure scan check boxes are selected but user could change selection according to his/her preference.

Custom SOAP Tag(s) Entry Screen:

![WSSAT - SOAP Tag Entry](https://github.com/YalcinYolalan/WSSAT/blob/master/images/CustomSOAPTagsScreen.png?raw=true)

•	Custom SOAP Header tags such as session token can be added from this screen. These tags will be included to each SOAP request.

## 2) Scanning REST API

•	User clicks the “**Scan REST Service**” button to enter REST API information from the screen below:

![WSSAT - Rest API Scan](https://github.com/YalcinYolalan/WSSAT/blob/master/images/RESTAPIScreen.png)

* **URL:** Enter API url. Replace parameter values with _$int$, $string$, $double$, $decimal$, $bool$_ that you want to attack. **Ex:** http://www.wstestapi.com/$int$/test/$string$/?param=$double$&&param2=$bool$
* **Method:** Select HTTP request method from dropdown (_GET, POST, PUT, DELETE_).
* **Post Data:** Enter Post Data if exists. **Ex:** {
"Id":$int$,
"Name":$string$,
"Age":$int$,
"Cars":[ $string$, $string$, $string$ ]
} 
(**Note that** all parameter values must be replaced with _$int$, $string$, $double$, $decimal$, $bool$_).
* **Content Type:** Select HTTP request content type from dropdown (_application/json, multipart/form-data, ... _).
* **Basic Authentication:** Enter basic authentication username and password if exist.

## 3) Reporting & Logging

•	When the scan finished, HTML report is generated and automatically launched on browser. If “**Create XML Report**” check box is selected, an XML report is generated as well. Find HTML and XML report files under "_Working Dir.\Last Created Folder (i.e. 20180327170503 - "yyyyMMddHHmmss" format)\Report_" directory.

•	You can modify HTML report format by editing "_Working Dir.\ReportTemplates\HTMLReportTemplate.html_" file.

•	If “**Debug**” check box is selected on WSSAT main screen, all requests and responses are logged into Logs folder. Find log and exception files under "_Working Dir.\Last Created Folder (i.e. 20180327170503 - "yyyyMMddHHmmss" format)\Logs_" directory.

Report Sample:

![WSSAT - Sample Report](https://github.com/YalcinYolalan/WSSAT/blob/master/images/ReportScreen.png?raw=true)

## 4) Vulnerability Management

•	You can add, update or delete vulnerabilities by just editing XML files located under _"WSSAT\WSSAT\XML\"_ directory.

## 5) Customizing Request Headers

•	User clicks the “_Scan->Add Custom Request Header_” menu item to customize User-Agent and enter optional custom request header item such as Cookie value from the screen below:

![WSSAT - Add Custom Request Header](https://github.com/YalcinYolalan/WSSAT/blob/master/images/CustomReqHeaderScreen.png?raw=true)


**USAGE OF WSSAT**
## 1) Scanning SOAP Web Service(s)

•	User clicks the “**Select WSDL List File**” button and selects the WSDL list file. WSDL list file contains WSDL urls and basic authentication username and password separated with "|" symbol. "#" symbol indicates comment out the line.

Sample WSDL File:

![Sample WSDL List File](https://github.com/YalcinYolalan/WSSAT/blob/master/images/WSDLListFile.png?raw=true)

File Selection Screen:

![First Screen](https://github.com/YalcinYolalan/WSSAT/blob/master/images/FileSelectionScreen.png?raw=true)

•	User clicks the “**Scan SOAP Service(s)**” button to starts the scan process. By default, both static, dynamic and information disclosure scan check boxes are selected but user could change selection according to his/her preference. If “**Debug**” check box is selected, all requests and responses are logged into Logs folder. Find log and exception files under "_Working Dir.\Last Created Folder (i.e. 20180327170503)\Logs_" directory.

## 2) Scanning REST API

•	User clicks the “**Scan REST Service**” button to enter REST API information from the screen below:



## 3) Reporting

•	When the scan finished, HTML report is generated and automatically launched on browser. If “**Create XML Report**” check box is selected, an XML report is generated as well. Find HTML and XML report files under "_Working Dir.\Last Created Folder (i.e. 20180327170503)\Report_" directory.


Sample Report:

![Sample Report](https://github.com/YalcinYolalan/WSSAT/blob/master/images/ReportScreen.png?raw=true)

# Insufficient Authentication Test

Vulnerability Type	Dynamic

**Test Web Service URI**	
http://www.wstest.com/XXE.asmx?WSDL

http://www.wstestauth.com/Authentication.asmx?WSDL|wsuser|Wspass123

**Vulnerable Code Block**	Each unauthenticated method

**Attack Payload**	Methods are called with default parameter values.

**Indications of Vulnerability**	

    Web server returned: Http status code is 200 (i.e. OK - The request has succeeded).

    Http status code is not equals to 401 (i.e. Unauthenticated/Authentication is required).




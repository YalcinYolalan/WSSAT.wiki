# Insufficient Authentication Test

Vulnerability Type	Dynamic

**Test Web Service URI**	
http://www.wstest.com/XXE.asmx?WSDL

http://www.wstestauth.com/Authentication.asmx?WSDL|wsuser|Wspass123

**Vulnerable Code Block**	Each unauthenticated method

**Attack Payload**	Methods are called with default parameter values.


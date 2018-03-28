# Weak WS-SecurityPolicy: Insufficient Supporting Token Protection Test

**Vulnerability Type**	Static

**Test Web Service URI**	http://[yourhostName]/InsufficientSupportingTokenProtection.wsdl

**Vulnerable Code Block**	
The following WS-SecurityPolicy entry allows UsernameTokens to be sent in SOAP messages without a signature or encryption:

    <sp:SupportingTokens xmlns:sp="http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200702">
        <wsp:Policy xmlns:wsp="http://schemas.xmlsoap.org/ws/2004/09/policy">
            <sp:UsernameToken sp:IncludeToken="http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200702/IncludeToken/AlwaysToRecipient" />
        </wsp:Policy>
    </sp:SupportingTokens>

**Indications of Vulnerability**	
    Static analysis reveals that the wsdl file does not contain any SupportingToken XML tag.

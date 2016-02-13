# Weak WS-SecurityPolicy: Tokens Not Protected Test

**Vulnerability Type**	Static

**Test Web Service URI**	http://www.wstest.com/TokensNotProtected.wsdl

**Vulnerable Code Block**	
The following WS-SecurityPolicy entry omits the _<ProtectTokens>_ tag:

    <sp:AsymmetricBinding xmlns:sp="http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200702">
        <s0:Policy xmlns:s0="http://schemas.xmlsoap.org/ws/2004/09/policy">
            <sp:InitiatorToken>
                <s0:Policy>
                    <sp:SamlToken sp:IncludeToken="http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200702/IncludeToken/AlwaysToRecipient">
                        <s0:Policy>
                            <sp:WssSamlV11Token10 />
                        </s0:Policy>
                    </sp:SamlToken>
                </s0:Policy>
            </sp:InitiatorToken>
            <sp:RecipientToken>
                <s0:Policy>
                    <sp:X509Token sp:IncludeToken="http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200702/IncludeToken/Never">
                        <s0:Policy>
                            <sp:WssX509V3Token10 />
                        </s0:Policy>
                    </sp:X509Token>
                </s0:Policy>
            </sp:RecipientToken>
            <sp:AlgorithmSuite>
                <s0:Policy>
                    <sp:Basic256 />
                </s0:Policy>
            </sp:AlgorithmSuite>
            <sp:Layout>
                <s0:Policy>
                    <sp:Lax />
                </s0:Policy>
            </sp:Layout>
            <sp:IncludeTimestamp />
            <!--<sp:ProtectTokens/>-->
            <sp:OnlySignEntireHeadersAndBody />
        </s0:Policy>
    </sp:AsymmetricBinding>

**Indications of Vulnerability**	

    Static analysis reveals that the wsdl file does not contain ProtectTokens XML tag.

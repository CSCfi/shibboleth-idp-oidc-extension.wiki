### Overview
The **OIDC.SSO** [[profile configuration|ProfileConfigurations]] bean enables support for oidc authorization and token endpoints.

**File(s)**: conf/relying-party.xml

### Activation

The following example enables this profile for RPs to access it in this server's _/idp/profile/oidc/authorize_ -endpoint. This example must be applied in the _conf/relying-party.xml_.

    <bean id="shibboleth.DefaultRelyingParty" p:responderIdLookupStrategy-ref="profileResponderIdLookupFunction" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                ...
                <bean parent="OIDC.SSO" p:postAuthenticationFlows="attribute-release" />
                ...
            </list>
        </property>
    </bean>



### Common Configuration

* **securityConfiguration** of type [SecurityConfiguration](https://build.shibboleth.net/nexus/service/local/repositories/site/content/java-identity-provider/3.3.1/apidocs/net/shibboleth/idp/profile/config/SecurityConfiguration.html) defaulting to a bean shibboleth.oidc.DefaultSecurityConfiguration. 

* **postAuthenticationFlows** of type List&lt;String&gt;. Ordered list of [profile interceptor flows](https://wiki.shibboleth.net/confluence/display/IDP30/ProfileInterceptConfiguration) to run after successful authentication.

* **defaultAuthenticationMethods** of type List&lt;Principal&gt;. Ordered list of Java Principals to be used to select appropriate login flow(s) to attempt, in the event that a relying party does not signal a preference. **Not supported yet.**

### [[Common OIDC Configuration|CommonOIDCProfileConfiguration]]

* **tokenEndpointAuthMethods** of type Collection&lt;String&gt;: The comma-separated list of supported _token_endpoint_auth_method_s_ for this profile. Default: _client_secret_basic_,_client_secret_post_,_client_secret_jwt_,_private_key_jwt_. Can be configured with _idp.oidc.tokenEndpointAuthMethods_ -propertiy in _conf/idp.properties_.

Eventhough the following options are not (yet) supported by OIDC.SSO the registration data is respected i.e. by limitig options for response or grant types enabled in registration also limits the available options for running successfullu OIDC.SSO.
 
* **authorizationCodeFlowEnabled** of type Predicate&lt;ProfileRequestContext&gt; defaulting to true. Whether to enable authorization code flow. **Not supported yet.**

* **hybridFlowEnabled** of type Predicate&lt;ProfileRequestContext&gt; defaulting to true. Whether to enable hybrid flow. **Not supported yet.**

* **implicitFlowEnabled** of type Predicate&lt;ProfileRequestContext&gt; defaulting to true. Whether to enable implicit flow.  **Not supported yet.**

* **refreshTokensEnabled** of type Predicate&lt;ProfileRequestContext&gt;: defaulting to true. Whether to enable refresh tokens support. **Not supported yet.**


### OIDC.SSO Configuration

* **authorizeCodeLifetime** of type Duration. Defaults to PT5M.

* **accessTokenLifetime** of type Duration. Defaults to PT10M.

* **iDTokenLifetime** of type Duration. Defaults to PT1H.

* **refreshTokenLifetime** of type Duration. Defaults to PT2H.

* **additionalAudiencesForIdToken** of type Collection&lt;String&gt;: The comma-separated list of strings. Empty by default.

* **acrRequestAlwaysEssential** of type Boolean defaulting to false. Whether to treat all acr claim requests as essential requests.

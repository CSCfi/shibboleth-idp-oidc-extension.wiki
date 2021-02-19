### Overview
The **OAUTH2.Introspection** [[profile configuration|ProfileConfigurations]] bean enables support for [OAuth2 Token Introspection](https://tools.ietf.org/html/rfc7662) endpoint.

The response parameters returned are active, scope, client_id, username, token_type, exp, iat, sub and iss.

**Released in version**:v1.1.0

**File(s)**: conf/relying-party.xml

### Activation

The following example enables this profile for RPs to access it in this server's _/idp/profile/oauth2/introspection_ -endpoint. This example must be applied in the _conf/relying-party.xml_.

    <bean id="shibboleth.DefaultRelyingParty" p:responderIdLookupStrategy-ref="profileResponderIdLookupFunction" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                ...
                <bean parent="OAUTH2.Introspection"/>
                ...
            </list>
        </property>
    </bean>
### Configuration

* **tokenEndpointAuthMethods** of type Collection&lt;String&gt;: The comma-separated list of supported _token_endpoint_auth_method_s_ for this profile. Default: _client_secret_basic_,_client_secret_post_,_client_secret_jwt_,_private_key_jwt_. Can be configured with _idp.oidc.tokenEndpointAuthMethods_ -propertiy in _conf/idp.properties_.

(Migrated)
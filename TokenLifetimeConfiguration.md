OIDC tokens have a lifetime. The sensible value for the lifetime depends on the use case and cannot be predetermined.

**File(s):** conf/idp.properties, conf/relying-party.xml

## Configuring default values in idp.properties
Default values for id token, access token and authorization code expiration may be changed in _idp.properties_.
* **idp.oidc.authorizeCode.defaultLifetime**, Default lifetime for authorize code, defaults to 5 minutes.
* **idp.oidc.accessToken.defaultLifetime**, Default lifetime for access token, defaults to 60 minutes.
* **idp.oidc.idToken.defaultLifetime**, Default lifetime for id token, defaults to 60 minutes.


## Overriding default values in relying-party.xml
The default values may be overridden by for example defining them per relying party. 

    <bean parent="RelyingPartyByName" c:relyingPartyIds="https://rp.example.org">
        <property name="profileConfigurations">
            <list>
                <bean parent="OIDC.SSO" p:iDTokenLifetime="PT2H}" p:accessTokenLifetime="PT2H}" p:authorizeCodeLifetime="PT10M}" />
            </list>
        </property>
    </bean>


Here is only a small set of new features to topic what is documented on [Shibboleth IdP 3 RelyingPartyConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/RelyingPartyConfiguration).

**File(s)**: conf/relying-party.xml

### Profile Configurations
There are five new profile configurations provided by the oidc extensions. 
* **[[OIDC.Keyset|OIDC.Keyset]]** to publish credentials in keyset.
* **[[OIDC.Registration|DynamicClientRegistration]]** for dynamic registration.
* **[[OIDC.SSO|OIDC.SSO]]** for authorization and token endpoints.
* **[[OIDC.UserInfo|OIDC.UserInfo]]** for userinfo endpoint.
* **[[OAUTH2.Revocation|OAUTH2.Revocation]]** for token revocation.

Keyset and Registration profiles should be included in **shibboleth.UnverifiedRelyingParty** bean and three other should be included in **shibboleth.DefaultRelyingParty** bean. 

### Example, disable dynamic registration

    <bean id="shibboleth.UnverifiedRelyingParty"  p:responderIdLookupStrategy-ref="profileResponderIdLookupFunction" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
            <!--
            <bean parent="OIDC.Registration" />
            -->
            </list>
        </property>
    </bean>


     
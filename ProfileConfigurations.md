Here is only a small set of new features to topic what is documented on [Shibboleth IdP 3 RelyingPartyConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/RelyingPartyConfiguration).

**File(s)**: conf/relying-party.xml

### Profile Configurations
There are six profile configurations provided by the oidc extensions. 
* **[[OIDC.Keyset|OIDC.Keyset]]** to publish credentials in keyset.
* **[[OIDC.Registration|DynamicClientRegistration]]** for dynamic registration.
* **[[OIDC.SSO|OIDC.SSO]]** for authorization and token endpoints.
* **[[OIDC.UserInfo|OIDC.UserInfo]]** for userinfo endpoint.
* **[[OAUTH2.Revocation|OAUTH2.Revocation]]** for token revocation.
* **[[OAUTH2.Introspection|OAUTH2.Introspection]]** for token introspection.

Keyset and Registration profiles should be included in **shibboleth.UnverifiedRelyingParty** bean and four other should be included in **shibboleth.DefaultRelyingParty** bean. 

(Migrated)

     
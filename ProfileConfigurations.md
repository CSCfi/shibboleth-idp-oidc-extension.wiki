Here is only a small set of new features to topic what is documented on [Shibboleth IdP 3 RelyingPartyConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/RelyingPartyConfiguration).

### Profile Configurations
There are three new profile configurations provided by the oidc extensions. 
* **[[OIDC.Registration|OIDC.Registration]]** for dynamic registration.
* **[[OIDC.SSO|OIDC.SSO]]** for authorization and token endpoints.
* **[[OIDC.UserInfo|OIDC.UserInfo]]** for userinfo endpoint.

The are all included in shibboleth.DefaultRelyingParty bean and therefore active by default. You may turn them off by deleting them from the bean. 
### Overview
The **OIDC.SSO** profile configuration bean enables support for oidc authorization and token endpoints.

**File(s)**: conf/relying-party.xml

### Configuration

* **securityConfiguration** of type [SecurityConfiguration](https://build.shibboleth.net/nexus/service/local/repositories/site/content/java-identity-provider/3.3.1/apidocs/net/shibboleth/idp/profile/config/SecurityConfiguration.html) defaulting to a bean shibboleth.oidc.DefaultSecurityConfiguration. 

* **postAuthenticationFlows** of type List< String >. Ordered list of [profile interceptor flows](https://wiki.shibboleth.net/confluence/display/IDP30/ProfileInterceptConfiguration) to run after successful authentication.

* **defaultAuthenticationMethods** of type List< Principal >. Ordered list of Java Principals to be used to select appropriate login flow(s) to attempt, in the event that a relying party does not signal a preference. **Not supported yet.**

* **pairwiseSubject** of type Predicate<ProfileRequestContext> defaulting to false. Used to determine if default subject should be pairwise if type is not informed in registration information.

* **authorizeCodeLifetime** of type Duration. Defaults to PT5M.

* **accessTokenLifetime** of type Duration. Defaults to PT60M.

* **IDTokenLifetime** of type Duration. Defaults to PT60M.


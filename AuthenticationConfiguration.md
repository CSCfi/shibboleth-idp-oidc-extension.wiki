**Current File(s)**: conf/authn/*

Here are only additional oidc extension specific additions to [Shibboleth IdP AuthenticationConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/AuthenticationConfiguration)

### General Configuration
OIDC extension provides a new oidc specific bean to inherit constants from to set _supportedPrincipals_ for authentication flows. For a authentication flow to be selected by acr in oidc authentication request or to define a value to be sent back as acr, the _supportedPrinncipals_  must contain a constant inherited from this bean.

* shibboleth.OIDCAuthnContextClassReference 

**File(s)**: conf/oidc-relying-party.xml

## Overview
Much of the principles presented on [Shibbboleth IdP RelyingPartyConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/RelyingPartyConfiguration) applies also to oidc relying parties. Note that the oidc relying party configuration is a separate configuration controlled by [conf/oidc-relying-party.xml](https://github.com/CSCfi/shibboleth-idp-oidc-extension/blob/master/roles/oidc-extension/templates/oidc-relying-party.xml) and it supports it's own set of beans.

## Beans
* **shibboleth.oidc.UnverifiedRelyingParty** - Configures OP behavior for unauthenticated/unverifiable requests.
* **shibboleth.oidc.DefaultRelyingParty** - Configures default OP behavior for authenticated/verified requests.
* **shibboleth.oidc.RelyingPartyOverrides** - Configures non-default IdP behavior for requests that meet activation conditions attached to overrides.
* **OIDCRelyingParty** - A template bean for use in defining OIDCRelyingParty overrides by hand.
* **OIDCRelyingPartyByName** - A template bean for defining RelyingParty overrides based on matching by name.
* **OIDC.SSO** - Default configuration for OIDC authorization flow.
* **OIDC.Registration** - Default configuration for OIDC registration flow.
## Properties
* **idp.oidc.issuer** - The unique name of the OP, used as the "issuer" in all OIDC flows.



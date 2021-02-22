The Shibboleth wiki page [RpUIContext](https://wiki.shibboleth.net/confluence/display/IDP30/RpUIContext) lists the context attributes that are populated from SAML metadata. That page also contains instructions how the attributes can be exploited in views.

The following attributes are populated from OIDC client metadata:

* *$rpUIContext.contactEmail(type)*: Corresponds to _contacts_ attribute in OIDC metadata. Type is currently always _support_.
* *$rpUIContext.informationURL*: Corresponds to _tos_uri_ attribute in OIDC metadata. The default language is _en_.
* *$rpUIContext.logo*: Corresponds to _logo_uri_ attribute in OICD metadata.
* *$rpUIContext.privacyStatementURL*: Corresponds to _policy_uri_ attribute in OIDC metadata.
* *$rpUIContext.serviceName*: Corresponds to _client_name_ attribute in OIDC metadata. _client_id_, if _client_name_ is not defined.

If the OIDC metadata does not contain language-specific settings, the default language is currently _en_.

(Migrated)
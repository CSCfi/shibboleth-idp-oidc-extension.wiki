This page documents oidc extension specific attribute encoders. Reader is assumed to be familiar with [Shibboleth IdP 3 AttributeEncoderPluginConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/AttributeEncoderPluginConfiguration). 

## Schema Name and Location
Attribute encoders are specified with the xsi:type attribute in a \<AttributeEncoder> . The oidc extension encoder types are defined in the org.geant.idpextension.oidc.attribute.encoder schema, which is located at https://github.com/CSCfi/shibboleth-idp-oidc-extension/blob/master/idp-oidc-extension-impl/src/main/resources/schema/idp-oidc-extension-attribute-encoder.xsd and used by the reference installation from classpath:/schema/idp-oidc-extension-attribute-encoder.xsd

## Common Attributes to all Shibboleth encoders
* **encodeType** is not supported. May be set on but has no effect.
* **activationConditionRef** is supported.


## AttributeEncoder Plugin Types
* [[oidcext:OIDCString|oidcext:OIDCString]] encodes an IdPAttribute with simple string values as a JSON object.
* [[oidcext:OIDCScopedString|oidcext:OIDCScopedString]] encodes an IdPAttribute with scoped values as a JSON object.
* [[oidcext:OIDCByte|oidcext:OIDCByte]] encodes an IdPAttribute with binary values as a JSON object.
This page documents oidc extension specific attribute encoders. The information on this page is additional to [Shibboleth IdP 3 AttributeEncoderPluginConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/AttributeEncoderPluginConfiguration). 

## Schema Name and Location
Attribute encoders are specified with the xsi:type attribute in a \<AttributeEncoder> . The oidc extension encoder types are defined in the org.geant.idpextension.oidc.attribute.encoder schema, which is located at https://github.com/CSCfi/shibboleth-idp-oidc-extension/blob/master/idp-oidc-extension-impl/src/main/resources/schema/idp-oidc-extension-attribute-encoder.xsd and used by the reference installation from classpath:/schema/idp-oidc-extension-attribute-encoder.xsd

## Common Attributes
* encodeType is not supported
* activationConditionRef is supported

## AttributeEncoder Plugin Types
* [[oidcext:OIDCString|oidcext:OIDCString]] encodes an IdPAttribute with simple string values as a JSON object with string value. 
* [[oidcext:OIDCScopedString|oidcext:OIDCScopedString]] encodes an IdPAttribute with scoped values as a JSON object with string value.
* [[oidcext:OIDCBase64|oidcext:OIDCBase64]] encodes an IdPAttribute with binary values as a  JSON object with Base64 string value.
* [[oidcext:OIDCStringArray|oidcext:OIDCStringArray]] encodes an IdPAttribute with simple string values as a JSON object with string array.
* [[oidcext:OIDCStringInteger|oidcext:OIDCStringInteger]] encodes an IdPAttribute with simple string values as a JSON object with integer value.	 
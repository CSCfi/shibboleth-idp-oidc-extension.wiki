This page documents oidc extension specific attribute encoders. Reader is assumed to be familiar with [Shibboleth IdP 3 AttributeEncoderPluginConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/AttributeEncoderPluginConfiguration). 

## Endpoint Attribute Resolving Principle
Authorize, Token and Userinfo endpoint all go trough attribute resolution and filtering phases. The reasoning behind this has been to create as stateless as possible OIDC implementation. Each endpoint is able to resolve attributes independently and information of the attributes to be released needs not to store to server side.  
 
## Schema Name and Location
Attribute encoders are specified with the xsi:type attribute in a \<AttributeEncoder> . The oidc extension encoder types are defined in the org.geant.idpextension.oidc.attribute.encoder schema, which is located at https://github.com/CSCfi/shibboleth-idp-oidc-extension/blob/master/idp-oidc-extension-impl/src/main/resources/schema/idp-oidc-extension-attribute-encoder.xsd and used by the reference installation from classpath:/schema/idp-oidc-extension-attribute-encoder.xsd

## Common Attributes to all oidc encoders
* **activationConditionRef**
* **asArray**, set values to JSON Array. Default value is false.
* **stringDelimiter**, delimiter used when catenating multiple values to single string. Default is " ". 
* **setToToken**, Default is "false". If set to true the value is to encoded to authorization code or to access token to ensure availability in token and userinfo endpoints. 


## AttributeEncoder Plugin Types
* [[oidcext:OIDCString|oidcext:OIDCString]] encodes an IdPAttribute with simple string values as a claim.
* [[oidcext:OIDCScopedString|oidcext:OIDCScopedString]] encodes an IdPAttribute with scoped values as a claim.
* [[oidcext:OIDCByte|oidcext:OIDCByte]] encodes an IdPAttribute with binary values as a claim.
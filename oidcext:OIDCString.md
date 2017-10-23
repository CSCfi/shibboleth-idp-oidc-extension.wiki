OIDCString encoder encodes an IdPAttribute with simple string values as a JSON object with string value. If IdPAttribute has multiple string values they are catenated to a single string value with space as delimeter.  Multiple values may be encoded also as JSON array. Strings parsable as integer may also be set as JSON integer. 

## Schema Name and Location
This xsi:type is defined by the org.geant.idpextension.oidc.attribute.encoder schema, which is located at https://github.com/CSCfi/shibboleth-idp-oidc-extension/blob/master/idp-oidc-extension-impl/src/main/resources/schema/idp-oidc-extension-attribute-encoder.xsd and used by the reference installation from classpath:/schema/idp-oidc-extension-attribute-encoder.xsd

## JSON Encoder Attributes 
* **asInt**, present value as a JSON integer. Default value is false.
* **asArray**, set values to JSON Array. Default value is false.
* **stringDelimiter**, delimiter used when catenating multiple values to single string. Default is " ". 

## Example
`<AttributeEncoder xsi:type="oidcext:OIDCString" name="affiliation" asArray="true"/>`
`<AttributeEncoder xsi:type="oidcext:OIDCString" name="age" asInt="true"/>`
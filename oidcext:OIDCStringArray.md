OIDCStringArray encoder encodes an IdPAttribute with simple string values as a JSON object with array of string values. If IdPAttribute has multiple string values they are placed all in their own index.

## Schema Name and Location
This xsi:type is defined by the org.geant.idpextension.oidc.attribute.encoder schema, which is located at https://github.com/CSCfi/shibboleth-idp-oidc-extension/blob/master/idp-oidc-extension-impl/src/main/resources/schema/idp-oidc-extension-attribute-encoder.xsd and used by the reference installation from classpath:/schema/idp-oidc-extension-attribute-encoder.xsd

## Example
`<AttributeEncoder xsi:type="oidcext:OIDCStringArray" name="affiliation"/>`
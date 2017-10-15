## Overview
The AttributeInOIDCRequestedClaims type is a matcher which returns attribute values after comparing them to requested claims parameter of oidc authentication request. The default functionality filters out all attribute values that do not have a matching claim in requested claim set's id token or user info sections.

## Schema Type and Location
The type itself is defined within the org.geant.idpextension.oidc.attribute.filter, the schema for which can be located at  https://github.com/CSCfi/shibboleth-idp-oidc-extension/blob/master/idp-oidc-extension-impl/src/main/resources/schema/idp-oidc-extension-afp.xsd. The reference project locates the schema from classpath:/schema/idp-oidc-extension-afp.xsd.

## Attributes
* **matchIfRequestedClaimsSilent** that is of type string. If no requested claim set exists in the authentication request none of the idp attribute values are filtered out. Default value of the flag is false.

* **matchOnlyUserInfo** that is of type string. The matching claim has to exist in user info section of requested claims set. Default value of the flag is false.

* **matchOnlyIDToken** that is of type string. The matching claim has to exist in id token section of requested claims set. Default value of the flag is false.

* **onlyIfEssential** that is of type string. The matching claim has to have essential flag on. Default value of the flag is false. **Not implemented yet!**

* **onlyIfValuesMatch** that is of type string. If the matching claim has values set, all idp attribute values not matching the requested values are filtered out. Default value of the flag is true. **Not implemented yet!**

## Example
Example reads "Apply this rule if the authentication request contains scope value mail".

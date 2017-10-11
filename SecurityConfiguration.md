Here is only a small set of new features to topic what is documented on [Shibboleth IdP 3 SecurityConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/SecurityConfiguration).

**File(s)**: conf/credentials.xml, conf/relying-party.xml, conf/idp.properties

## Credentials
The installation uses separate (from saml2) credential configuration for oidc flow. The oidc credentials are not created during ansible installation, so a new set of keys needs to be created unless you are just playing with the installation. There is a property _idp.signing.oidc.key_ in _idp.properties_ that should point to a JWK resource used for signing. The actual bean ([[BasicJWKCredentialFactoryBean|CredentialBeanFactories]]) using the property is defined in _credentials.xml_.

The new JWK credential may be used for signing saml2 responses and other way around, standard shibboleth signing credentials may be used for signing oidc responses. Using standard shibboleth credentials has some shortcomings/limitations: 1) The signing credential key has to be of type RSA or EC. 2) The intended signing algorithm is decided based on the key type, either RS256 or ES256. 3) If the credential has a key name defined, the first key name located is used as key id for signing operation. 

Word of warning, should you want to start using for instance saml2 default credentials for oidc (or JWKs for saml2) and you are not familiar with credential configurations, please read shibboleth wiki on multiple credentials first. It helps you to track and make correct modifications. 

## Signing Enablement
The target is to have oidc profile configurations that behave for signing (and for encryption once implemented) in conformance to specifications by default. It is however possible to deviate from the default by overriding it in protocol configuration.

Following example turns off signing of ID Tokens for relying party. 

    <bean parent="RelyingPartyByName" c:relyingPartyIds="https://rp.example.org">
        <property name="profileConfigurations">
            <list>
                <bean parent="OIDC.SSO" p:securityConfiguration-ref="shibboleth.oidc.DefaultSecurityConfiguration" p:signIDTokens="false" />
            </list>
        </property>
    </bean>
 
## Beans
* **shibboleth.oidc.DefaultSecurityConfiguration**, security configuration for oidc sso. Uses JWK credentials for signing.
## Properties
Properties defined in _idp.properties_ directly related to this configuration area follow:
* **idp.signing.oidc.key**, Resource containing JWK for signing, typically a file in the credentials directory


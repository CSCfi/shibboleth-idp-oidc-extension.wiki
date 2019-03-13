Here is only a small set of new features to topic what is documented on [Shibboleth IdP 3 SecurityConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/SecurityConfiguration).

**File(s)**: conf/credentials-oidc.xml, conf/oidc-relying-party.xml, conf/idp-oidc.properties

## Credentials
The default configuration uses separate (from saml2) credential configuration for oidc flows. There are three properties _idp.signing.oidc.rs.key_ , _idp.signing.oidc.es.key_  and _idp.signing.oidc.rsa.enc.key_ in _idp-oidc.properties_ that point to a JWK resources used for signing and decryption. The actual beans ([[BasicJWKCredentialFactoryBean|CredentialBeanFactories]]) using the properties are defined in _credentials-oidc.xml_. 

The JWK credential may be used for signing saml2 responses and other way around, standard shibboleth signing/encryption credentials may applied in oidc security configuration. When using any type of credential, the signing configuration in security configuration must be of a type suitable for oidc and the credential - for instance signing configuration shibboleth.SigningConfiguration.RS256 for RSA credential. 

## Changing the credential, per-profile example
Let's assume you need to use EC key instead of the installations default RSA key for given RP. 

First you need to generate the key and then define a new credential for it in credentials.xml

    <bean id="shibboleth.oidc.SpecialSigningCredential"
      class="org.geant.idpextension.oidc.profile.spring.factory.BasicJWKCredentialFactoryBean"
      p:jWKResource="/opt/shibboleth-idp/credentials/my-idp-signing-es256.jwk" />

Second step is creating a new security configuration and then applying that for the client in relying-party.xml.

    <bean id="SpecialSecurityConfig" parent="shibboleth.oidc.DefaultSecurityConfiguration">
    <property name="signatureSigningConfiguration">
        <bean parent="shibboleth.SigningConfiguration.ES256" p:signingCredentials-ref="shibboleth.oidc.SpecialSigningCredential" />
    </property>
    </bean>

    <bean parent="RelyingPartyByName" c:relyingPartyIds="https://needy.rp.example.org">
        <property name="profileConfigurations">
            <list>
                <bean parent="OIDC.SSO"  p:securityConfiguration-ref="SpecialSecurityConfig" />
            </list>
        </property>
    </bean>

As a result EC key and ES256 algorithm is used for rp "needy". 

 
## Beans
* **shibboleth.oidc.DefaultSecurityConfiguration**, security configuration for oidc sso. 
* **shibboleth.SigningConfiguration.RS256**, default signing configuration for oidc sso. 
* **shibboleth.SigningConfiguration.RS384**, RSA signing configuration for oidc sso. 
* **shibboleth.SigningConfiguration.RS512**, RSA signing configuration for oidc sso. 
* **shibboleth.SigningConfiguration.ES256**, EC signing configuration for oidc sso. 
* **shibboleth.SigningConfiguration.ES384**, EC signing configuration for oidc sso. 
* **shibboleth.SigningConfiguration.ES512**, EC signing configuration for oidc sso. 
* **shibboleth.SigningConfiguration.HS256**, HMAC signing configuration for oidc sso. 
* **shibboleth.SigningConfiguration.HS384**, HMAC signing configuration for oidc sso. 
* **shibboleth.SigningConfiguration.HS512**, HMAC signing configuration for oidc sso. 
* **shibboleth.oidc.DefaultSigningCredential**, credentials for oidc sso. 
## Properties
Properties defined in _idp.properties_ directly related to this configuration area follow:
* **idp.signing.oidc.key**, Resource containing JWK for signing, typically a file in the credentials directory


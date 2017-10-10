## BasicJWKCredentialFactoryBean - org.geant.idpextension.oidc.profile.spring.factory.BasicJWKCredentialFactoryBean
This is a bean factory configured from resources for Credentials based on JWKs. 
### Parameters
* **jWKResource**, resource containing JWK.
### Example
    <bean id="shibboleth.oidc.DefaultSigningCredential"
        class="org.geant.idpextension.oidc.profile.spring.factory.BasicJWKCredentialFactoryBean"
        p:jWKResource="%{idp.signing.oidc.key}" />
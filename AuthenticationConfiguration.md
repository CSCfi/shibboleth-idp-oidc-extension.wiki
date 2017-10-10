**Current File(s)**: conf/authn/*

Here are only additional oidc extension specific additions to [Shibboleth IdP AuthenticationConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/AuthenticationConfiguration)

### General Configuration
OIDC extension provides a new oidc specific bean to inherit authentication method principals from. This principal may be set as  _supportedPrincipals_ for authentication flows. For oidc requests and responses only principals inherited from this specific bean are considered as valid.

* shibboleth.OIDCAuthnContextClassReference 

The only supported comparison type is exact. The weighted map also applies to principals inherited from this bean.

## Example
    <bean id="authn/Password" parent="shibboleth.AuthenticationFlow"
                p:passiveAuthenticationSupported="true"
                p:forcedAuthenticationSupported="true" >
        <property name="supportedPrincipals">
            <list>
              <bean parent="shibboleth.SAML2AuthnContextClassRef"
                  c:classRef="urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport" />
              <bean parent="shibboleth.SAML2AuthnContextClassRef"
                  c:classRef="urn:oasis:names:tc:SAML:2.0:ac:classes:Password" />
              <bean parent="shibboleth.SAML1AuthenticationMethod"
                  c:method="urn:oasis:names:tc:SAML:1.0:am:password" />
              <bean parent="shibboleth.OIDCAuthnContextClassReference"
                  c:classRef="password" />
            </list>
          </property>
    </bean>

## Beans
* **shibboleth.OIDCAuthnContextClassReference**, parent bean for attaching oidc authentication method principal constants to flows.
* **shibboleth.OIDCAuthnMethodExact**, for the shibboleth.AuthnComparisonRules map.
**Current File(s)**: conf/relying-party.xml, conf/idp-oidc.properties
**Format**: Native Spring
**Updated for 3.0: https://wiki.shibboleth.net/confluence/display/IDPPLUGINS/OPDynamicClientRegistration

## Overview

The **OIDC.Registration** profile configuration bean enables support for the [OpenID Connect Dynamic Client Registration 1.0](https://openid.net/specs/openid-connect-registration-1_0.html). Currently the clients (relying parties) cannot be authenticated during the protocol sequence, so the only way to exploit this profile is through **shibboleth.UnverifiedRelyingParty**, see [RelyingPartyConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/RelyingPartyConfiguration).

## Profile configuration

In addition to the options defined for [CommonOIDCProfileConfiguration](https://github.com/CSCfi/shibboleth-idp-oidc-extension/wiki/CommonOIDCProfileConfiguration), the following configuration options can be used for the profile configuration:

* _securityConfiguration_: An object containing all of the default security-related objects. Currently only client ID generation (through Security Configuration’s idGenerator -property). Default: reference to _shibboleth.oidc.DefaultSecurityConfiguration_.
* _registrationValidityPeriod_: The period how long the dynamic registration should stay valid. Default PT24H, can be configured with _idp.oidc.dynreg.defaultRegistrationValidity_ -property in _conf/idp.properties_.
* _secretExpirationPeriod_: The period how long the client secret is valid. Default P12M, can be configured with _idp.oidc.dynreg.defaultSecretExpiration_ -property in _conf/idp.properties_.

### Activation
The following example enables this profile for clients to access it in this server's _/idp/profile/oidc/register_ -endpoint. This example must be applied in the _conf/relying-party.xml_.

    <bean id="shibboleth.UnverifiedRelyingParty" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                ...
                <bean parent="OIDC.Registration" />
                ...
            </list>
        </property>
    </bean>

## Storage configuration

The dynamic client registration implementation exploits a [StorageService](https://wiki.shibboleth.net/confluence/display/IDP30/StorageConfiguration) for storing the dynamically registered clients. The interoperability has been verified with *shibboleth.StorageService* (in-memory) and *shibboleth.JPAStorageService* (RDBMS, default). The expired client informations are automatically cleaned from the storage.

The desired storage service can be configured with the option _idp.oidc.dynreg.StorageService_ in _conf/idp.properties_. Also note that the deployer must configure a [StorageServiceClientInformationResolver](https://github.com/CSCfi/shibboleth-idp-oidc-extension/wiki/MetadataConfiguration#storageserviceclientinformationresolver) exploiting the same storage service where the dynamically registered clients are stored.

## Messaging

The following [standard metadata](https://openid.net/specs/openid-connect-registration-1_0.html#ClientMetadata) values are currently supported:

* _redirect_uris_: Must be defined in the request.
* _response_types_: _code_ by default if not defined in the request.
* _grant_types_: authorization_code, implicit and refresh_token.
* _application_type_:
* _contacts_:
* _subject_type_: The default value can be configured with property _idp.oidc.dynreg.defaultSubjectType_ in _conf/idp.properties_.
* _jwks_ and _jwks_uri_:
* _token_endpoint_auth_method_: 
* _logo_uri_:
* _policy_uri_:
* _tos_uri_:

In addition to the standard values, the following is supported.

* _scope_: If present, all the requested scopes are added to the stored client metadata. If not present, then the default scope set is stored. The default scope (space-separated list of values, e.g. "openid info") can be configured with property _idp.oidc.dynreg.defaultScope_ in _conf/idp-oidc.properties_.

All the other (standard or not) values in the request messages are currently ignored. The response message contains all the values that were stored by the OP during the sequence.
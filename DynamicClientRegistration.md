**Current File(s)**: conf/relying-party.xml, conf/idp.properties

**Format**: Native Spring

## Overview

The **OIDC.Registration** profile configuration bean enables support for the [OpenID Connect Dynamic Client Registration 1.0](https://openid.net/specs/openid-connect-registration-1_0.html). Currently the clients (relying parties) cannot be authenticated during the protocol sequence, so the only way to exploit this profile is through **shibboleth.UnverifiedRelyingParty**, see [RelyingPartyConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/RelyingPartyConfiguration).

## Profile configuration

The following configuration options can be used for the profile configuration:

* _securityConfiguration_: An object containing all of the default security-related objects. Currently only client ID generation (through Security Configuration’s idGenerator -property). Default: reference to _shibboleth.oidc.DefaultSecurityConfiguration_.
* _registrationValidityPeriod_: The period how long the dynamic registration should stay valid. Default PT24H, can be configured with _idp.oidc.dynreg.validity_ -property in _conf/idp.properties_.

### Example

The following example enables this profile with default settings for all clients that are able to access this server's _/idp/profile/oidc/register_ -endpoint. This snippet must be included in the _conf/relying-party.xml_.

    <bean id="shibboleth.UnverifiedRelyingParty" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                <bean parent="OIDC.Registration" />
            </list>
        </property>
    </bean>

## Storage configuration

The dynamic client registration implementation exploits a [StorageService](https://wiki.shibboleth.net/confluence/display/IDP30/StorageConfiguration) for storing the dynamically registered clients. The interoperability has been verified with *shibboleth.StorageService* (in-memory) and *shibboleth.JPAStorageService* (RDBMS, default). The expired client informations are automatically cleaned from the storage.

The desired storage service can be configured with the option _idp.oidc.dynreg.StorageService_ in _conf/idp.properties_. Also note that the deployer must configure a [StorageServiceClientInformationResolver](https://github.com/CSCfi/shibboleth-idp-oidc-extension/wiki/MetadataConfiguration#storageserviceclientinformationresolver) exploiting the same storage service where the dynamically registered clients are stored.
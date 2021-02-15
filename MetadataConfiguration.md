**Current File(s)**: conf/oidc-metadata-providers.xml

## Overview

In the similar way as with SAML, the trusted OIDC relying parties are configured via metadata or by enabling profiles for unverified RPs.

The trusted metadata sources are configured by adding bean-references to the list named _shibboleth.oidc.ClientInformationResolvers_ inside the _oidc-metadata-providers.xml_ -file. The default configuration contains two resolvers (_ExampleFileResolver_ and _ExampleStorageClientInformationResolver_), see below:

    <util:list id="shibboleth.oidc.ClientInformationResolvers"
        value-type="org.geant.idpextension.oidc.metadata.resolver.ClientInformationResolver">
        <ref bean="ExampleFileResolver" />
        <ref bean="ExampleStorageClientInformationResolver" />
    </util:list>

## ClientInformationResolver Types

### Common configuration properties

The following configuration properties are common for all resolvers:

* _failFastInitialization_ (true/false, defaults to true, since v2.0.0): Whether to fail initialization of the underlying ClientInformationResolverService (and possibly the IdP as a whole) if the initialization of a metadata provider fails. When false, the IdP may start, and will continue to attempt to reload valid metadata if configured to do so, but operations that require valid metadata will fail until it does.

### ChainingClientInformationResolver

The _ChainingClientInformationResolver_ combines multiple client information resolvers.

**Configuration properties**

* _resolvers_: The list of client information resolvers to be included in this chain.

**Example**

An example below defines a _ChainingClientInformationResolver_, chaining two resolvers called _AnotherExampleResolver1_ and _AnotherExampleResolver2_.

    <bean id="ExampleChainingResolver"
        class="org.geant.idpextension.oidc.metadata.impl.ChainingClientInformationResolver"
        p:id="ExampleChainResolver1" 
        p:resolvers-ref="ExampleChainedResolvers1"/>

    <util:list id="ExampleChainedResolvers1"
        value-type="org.geant.idpextension.oidc.metadata.resolver.ClientInformationResolver">
        <ref bean="AnotherExampleResolver1" />
        <ref bean="AnotherExampleResolver2" />
    </util:list>

### FilesystemClientInformationResolver

The _FilesystemClientInformationResolver_ loads client information from a JSON file located on the file system of the IdP.

**Configuration properties**

* _minRefreshDelay_ ([duration](http://www.w3.org/TR/xmlschema-2/#duration)): Lower bound on the next file refresh from the time calculated based on the previous attempt. This duration is used for the next attempt if the file was not existing or accessible.

* _maxRefreshDelay_ ([duration](http://www.w3.org/TR/xmlschema-2/#duration)): Upper bound on the next file refresh from the time calculated based on the previous attempt.

**File structure**

At minimum, the following objects must be declared in the JSON file:

* _client_id_: The client identifier as string.
* _response_types_: The accepted response types for the client as array of strings.
* _scope_: The accepted scopes for the client. Space-separated list in one string.
* _redirect_uris_: The accepted redirect URIs for the client. An array of strings.

An example of the JSON file with minimal settings:

    {
        "scope": "openid info profile email address phone",
        "redirect_uris": ["https://192.168.0.150/static"],
        "client_id": "demo_rp",
        "response_types": ["id_token"]
    }

Multiple RPs can also be configured in a single file. They must be included inside a JSON array in the following way:

    [
        {
            "scope": "openid info profile email address phone",
            "redirect_uris": ["https://192.168.0.150/static1"],
            "client_id": "demo_rp1",
            "response_types": ["id_token"]
        },
        {
            "scope": "openid info profile email address phone",
            "redirect_uris": ["https://192.168.0.150/static2"],
            "client_id": "demo_rp2",
            "response_types": ["id_token"]
        }
    ]
 

**Example**

An example below defines a _FilesystemClientInformationResolver_, fetching the client information details from a file called _/opt/shibboleth-idp/metadata/oidc-client.json_.

    <bean id="ExampleFileResolver"
        class="org.geant.idpextension.oidc.metadata.impl.FilesystemClientInformationResolver"
        p:id="ExampleFileResolver1" p:maxRefreshDelay="PT4H" p:minRefreshDelay="PT1H">
        <constructor-arg>
            <bean class="java.io.File" id="ExampleFile">
                <constructor-arg type="String" value="/opt/shibboleth-idp/metadata/oidc-client.json" />
            </bean>
        </constructor-arg>
    </bean>

### StorageServiceClientInformationResolver

The _StorageServiceClientInformationResolver_ fetches client information from a [StorageService](https://wiki.shibboleth.net/confluence/display/IDP30/StorageConfiguration) configured for the resolver.

**Configuration properties**

* _storageService_: The IdP storage service to be used for fetching the resolvers. The interoperability has been verified with *shibboleth.StorageService* (in-memory, not persistent) and *shibboleth.JPAStorageService* (RDBMS).

**Example**

An example below defines a _StorageServiceClientInformationResolver_ that exploits database-backed storage service (_shibboleth.JPAStorageService_) for fetching the resolvers.

    <bean id="ExampleStorageClientInformationResolver"
        class="org.geant.idpextension.oidc.metadata.impl.StorageServiceClientInformationResolver"
        p:id="ExampleStorageResolver1" p:storageService-ref="shibboleth.JPAStorageService"/>

(Migrated)
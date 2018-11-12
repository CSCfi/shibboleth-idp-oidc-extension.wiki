In this topic we install oidc extension archive on top of existing shibboleth idp installation. After Installation we will also make the necessary initial configurations for you to board your first relying party.

### Install the archive
Archive contains the necessary binaries, flows and configurations. By first extracting the archive and then rebuilding the shibboleth idp package necessary jars will be included to shibboleth idp. Please note that you do need to change the default ownership of the extracted files to match your existing shibboleth idp installation.

    cd /opt/shibboleth-idp
    tar -xf path/to/idp-oidc-extension-distribution-0.8.0-bin.tar.gz --strip-components=1
    bin/build.sh

### Import oidc extension configuration files
The extension configuration files need to be imported to your shibboleth idp. The instruction show which files you need to import or you may also take alternative approach of just copying the beans.
 
#### Import global-oidc.xml to global.xml
  
    nano /opt/shibboleth-idp/conf/global.xml

Add following to global.xml:
    
    <!-- oidc extension global bean definitions -->
    <import resource="global-oidc.xml" />

#### Import credentials-oidc.xml to credentials.xml

    nano /opt/shibboleth-idp/conf/credentials.xml

Add following to credentials.xml:

    <!-- oidc extension default credential definitions -->
    <import resource="credentials-oidc.xml" />

#### Import services-oidc.xml to services.xml

    nano /opt/shibboleth-idp/conf/services.xml

Add following to services.xml:

    <!-- oidc extension services definitions -->
    <import resource="services-oidc.xml" />

#### Import oidc-relying-party.xml to relying-party.xml

    nano /opt/shibboleth-idp/conf/relying-party.xml

Add following to relying-party.xml:

    <!-- oidc extension relying party definitions -->
    <import resource="oidc-relying-party.xml" />

#### Add oidc-subject.properties and idp-oidc.properties as additional properties in idp.properties

    nano /opt/shibboleth-idp/conf/idp.properties

Modify idp.additionalProperties to include oidc-subject.properties and idp-oidc.properties:

    idp.additionalProperties=/conf/ldap.properties, /conf/saml-nameid.properties, /conf/services.properties,/conf/authn/duo.properties, /conf/oidc-subject.properties, /conf/idp-oidc.properties

### Generate and set default keys
The default configuration expects to have two keys that we need to generate.

Generate keys to temporary files:    

    java -jar /opt/shibboleth-idp/bin/json-web-key-generator.jar -t RSA -s 2048 -u sig -i defaultRSA -p > tmpRSA
    java -jar /opt/shibboleth-idp/bin/json-web-key-generator.jar -t EC -c P-256 -u sig -i defaultEC -p > tmpEC

Set generated RSA keypair, section named as "Full key", from tmpRSA to idp-signing-rs.jwk. 

    nano /opt/shibboleth-idp/credentials/idp-signing-rs.jwk

    {
    "kty": "RSA",
    "d": "gv7aqFcXV86j... ...l2j013JeSgQ",
    "e": "AQAB",
    "use": "sig",
    "kid": "defaultRSA",
    "n": "pNf03ghVzMAw5sW.. ...RcslgXPqb6VOTJBVw"
    }

Set generated EC keypair, section named as "Full key", from tmpEC to idp-signing-es.jwk. 

    nano /opt/shibboleth-idp/credentials/idp-signing-es.jwk

    {
    "kty": "EC",
    "d": "CO-.. ..oA0",
    "crv": "P-256",
    "use": "sig",
    "kid": "testkeyES",
    "x": "2uzfE.. ..KTrGPAmUis",
    "y": "1441... ...t_SJTw8I5wwgLQ",
    "alg": "ES256"
    }

### Restart
Now you should be able to restart shibboleth idp without any errors. 

### Issuer, keyset and openid configuration
Set your issuer value to idp-oidc.properties

    # Set the Open ID Connect Issuer value
    idp.oidc.issuer = https://your.issuer.example.com

The value must be URL using the https scheme that contains scheme, host, and optionally, port number and path components and no query or fragment components. And it must resolve to the deployment in question. 
 
Common way for relying parties to initialize themselves for the provider is to read openid-configuration as defined in https://openid.net/specs/openid-connect-discovery-1_0.html. Template for the file is located in

    /opt/shibboleth-idp/static/.well-known/openid-configuration

You should update it to match your configuration. At minimum this means replacing {{ service_name }} with host part your issuer. For relying party to locate the file you must configure your container to publish it in location:

    https://your.issuer.example.com/.well-known/openid-configuration   

The openid configuration template references a key set file "jwks_uri":"https://{{ service_name }}/oidc/keyset.jwk". In the defined location you need to publish the public parts of your ec and rsa keys. Copy the public parts from files tmpEC and tmpRSA to following structure. The temporary files may now be deleted.

    {
      "keys": [
      {
        "kty": "RSA",
        ...
      },
      {
        "kty": "EC",
        ...
      }
      ]
    }

If you followed the openid configuration template the keyset should be available at

    https://your.issuer.example.com/oidc/keyset.jwk

Now, if you have both openid configuration and keyset published you are ready to onboard your first relying party.


### Add first relying party

#### Profile Configurations
We need to enable profile configurations for authorization and token endpoints (OIDC.SSO), userinfo endpoint (OIDC.UserInfo) and token revocation (OAUTH2.Revocation). There are also profile configurations but we leave them out for now.

    nano /opt/shibboleth-idp/conf/relying-party.xml  

    <bean id="shibboleth.DefaultRelyingParty" p:responderIdLookupStrategy-ref="profileResponderIdLookupFunction"   parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                <bean parent="Shibboleth.SSO" p:postAuthenticationFlows="attribute-release" />
                <ref bean="SAML1.AttributeQuery" />
                <ref bean="SAML1.ArtifactResolution" />
                <bean parent="SAML2.SSO" p:postAuthenticationFlows="attribute-release" />
                <ref bean="SAML2.ECP" />
                <ref bean="SAML2.Logout" />
                <ref bean="SAML2.AttributeQuery" />
                <ref bean="SAML2.ArtifactResolution" />
                <ref bean="Liberty.SSOS" />
                <bean parent="OIDC.SSO" p:postAuthenticationFlows="attribute-release" />
                <bean parent="OIDC.UserInfo"/>
                <bean parent="OAUTH2.Revocation"/>
            </list>
        </property>
    </bean>

#### Prepare filters and resolvers to release sub claim.
There are two example files on how to resolver and filter attributes, attribute.resolver-oidc.xml and attribute-filter-oidc.xml. At minimum you need to apply sub claim attribute resolving and resolve it for the clients.

Add subject resolution and data connector for it. Notice the new namespace definition you will have to include.

    nano /opt/shibboleth-idp/conf/attribute-resolver.xml

    <AttributeResolver xmlns="urn:mace:shibboleth:2.0:resolver" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:oidcext="org.geant.idpextension.oidc.attribute.encoder"
    xsi:schemaLocation="urn:mace:shibboleth:2.0:resolver http://shibboleth.net/schema/idp/shibboleth-attribute-resolver.xsd org.geant.idpextension.oidc.attribute.encoder classpath:/schema/idp-oidc-extension-attribute-encoder.xsd">
    <!-- ========================================== -->
    <!-- Attribute Definitions -->
    <!-- ========================================== -->


    <!-- Subject Identifier is a attribute that must always be resolved.
    There has to be exactly one resolved and filtered attribute that would be encoded as 'sub'.
    This example attribute (the data connector actually ) will generate public or pairwise 'sub' depending on client registration data.  -->

    <AttributeDefinition id="subject" xsi:type="Simple" activationConditionRef="SubjectRequired">
        <InputDataConnector ref="computedSubjectId" attributeNames="subjectId"/>
        <AttributeEncoder xsi:type="oidcext:OIDCString" name="sub" />
    </AttributeDefinition>

    <!-- ========================================== -->
    <!-- Data Connectors -->
    <!-- ========================================== -->

    <!-- Data Connector for generating 'sub' claim.
         The connector may be used to generate both public and pairwise subject values -->
    <DataConnector id="computedSubjectId" xsi:type="ComputedId"
            generatedAttributeID="subjectId"
            sourceAttributeID="%{idp.oidc.subject.sourceAttribute}"
            salt="%{idp.oidc.subject.salt}"
            algorithm="%{idp.oidc.subject.algorithm:SHA}"
            encoding="%{idp.oidc.subject.encoding:BASE32}">
            <Dependency ref="%{idp.oidc.subject.sourceAttribute}"/>
    </DataConnector>   

Add now a filtering rule that releases the claim to all openid connect relying parties. Notice the new namespace definition you will have to include.

    nano /opt/shibboleth-idp/conf/attribute-filter.xml 

    <AttributeFilterPolicyGroup id="ShibbolethFilterPolicy" xmlns="urn:mace:shibboleth:2.0:afp"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:oidcext="org.geant.idpextension.oidc.attribute.filter"
    xsi:schemaLocation="urn:mace:shibboleth:2.0:afp http://shibboleth.net/schema/idp/shibboleth-afp.xsd org.geant.idpextension.oidc.attribute.filter classpath:/schema/idp-oidc-extension-afp.xsd">


    <AttributeFilterPolicy id="OPENID_SCOPE">
        <PolicyRequirementRule xsi:type="oidcext:OIDCScope" value="openid" />
        <AttributeRule attributeID="subject">
            <PermitValueRule xsi:type="ANY" />
        </AttributeRule>
    </AttributeFilterPolicy> 
#### Add RP as trusted client
Add a file metadaresolver by enabling the commented out example from oidc-metadata-providers.xml

    nano /opt/shibboleth-idp/conf/oidc-metadata-providers.xml

    <util:list id="shibboleth.oidc.ClientInformationResolvers"
        value-type="org.geant.idpextension.oidc.metadata.resolver.ClientInformationResolver">
        <ref bean="ExampleFileResolver" />
        <ref bean="ExampleStorageClientInformationResolver" />
    </util:list>

    <bean id="ExampleFileResolver"
        class="org.geant.idpextension.oidc.metadata.impl.FilesystemClientInformationResolver"
        p:id="ExampleFileResolver1"
        p:remoteJwkSetCache-ref="shibboleth.oidc.RemoteJwkSetCache">
        <constructor-arg>
            <bean class="java.io.File" id="ExampleFile">
                <constructor-arg type="String" value="/opt/shibboleth-idp/metadata/oidc-client.json" />
            </bean>
        </constructor-arg>
    </bean>

Add finally the client registration data

    nano /opt/shibboleth-idp/metadata/oidc-client.json

    [
      {"scope":"openid phone","redirect_uris":["https://demorp.example.com/redirect_uri"],"client_id":"demo_rp","client_secret":"secret","response_types":["code"],"grant_types":["authorization_code"]}
    ]

You will have to of course set the data to match the client you are using. This is example of registrating a client with single redirect uri to perform code flow and having possibility to request for scope 'phone'.

### Restart
You should now be able to authenticate with the client. Happy configuring!


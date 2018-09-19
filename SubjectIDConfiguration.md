# Subject in first beta release
## Overview
Subject Identifier is a locally unique and never reassigned identifier for the user. It differs from other user claims by the fact that it's presence is always required in id token and userinfo responses. There are two types of subject identifiers, public and and pairwise. If the OP is able to generate both kind of identifiers, client may select the type in registration phase. 

Public Subject Identifier is same for each client. It is a case sensitive string of less than 256 ASCII characters. It may be opaque "AItOawmwtWwcT0k51BayewNvutrJUqsvl6qs7A4" or have plain text form like "tedtester".

Pairwise Subject Identifier is different to each client or to group of clients. It must not be reversible to any actual user. 

## Configuration
Subject Identifier value is any value of any attribute that will be encoded as claim "sub". There must always be exactly one such attribute remaining after filtering phase. The provided example configuration has attribute and data connector defined to generate both public and pairwise subject identifiers for the clients. 

    <AttributeDefinition id="subject" xsi:type="Simple" activationConditionRef="SubjectRequired">
        <InputDataConnector ref="computedSubjectId" attributeNames="subjectId"/>
        <AttributeEncoder xsi:type="oidcext:OIDCString" name="sub" />
    </AttributeDefinition>

    <DataConnector id="computedSubjectId" xsi:type="ComputedId"
            generatedAttributeID="subjectId"
            sourceAttributeID="%{idp.oidc.subject.sourceAttribute}"
            salt="%{idp.oidc.subject.salt}"
            algorithm="%{idp.oidc.subject.algorithm:SHA}"
            encoding="%{idp.oidc.subject.encoding:BASE32}">
            <Dependency ref="%{idp.oidc.subject.sourceAttribute}"/>
    </DataConnector>
### Changing the way subject is generated
## Beans


# Subject in alpha releases
Subject identifier is generated with mechanism closely related to [Shibboleth Name ID](https://wiki.shibboleth.net/confluence/display/IDP30/NameIDGenerationConfiguration) generation. The subject identifier generation uses [saml2 persistent id generator](https://wiki.shibboleth.net/confluence/display/IDP30/PersistentNameIDGenerationConfiguration) to produce the actual value. Many of the concerns related to generating persistent saml2 identifier applies also to generating oidc subject identifier. Deployer is instructed to read Shibboleth wiki on the matter.

**File(s)**: conf/oidc-subject.xml, conf/oidc-subject.properties

## Overview
Generation of OIDC Subject Identifier is handled by a dedicated implementation of NameIdentifierGeneration service. 

The oidc-subject.xml file is used to control the generation of subject identifier content. The list contains two predefined generators, one for public subject identifier and one for pairwise. If deployer wants add different generators of same type (for instance rp specific generator) activationconditions must be used to guarantee that exactly one generator of the specific type is activated. 

The subject type (public, pairwise) is selected based on information provided by the client in registration. If client provides no such information default type public is used.  

## Configuration of source attributes, computed and stored ID strategies.
The subject identifier generation type is controlled in oidc-subject.properties file. Much of the issues explained on [saml2 persistent id generator](https://wiki.shibboleth.net/confluence/display/IDP30/PersistentNameIDGenerationConfiguration) apply also here.
The provided oidc-subject.properties contains following properties:


* **idp.oidc.subject.sourceAttribute** - Comma-delim'd List. List of attributes to search for a value to uniquely identify the subject of a persistent identifier, it MUST be stable, long-lived, and non-reassignable
* **idp.oidc.subject.useUnfilteredAttributes** - Boolean, defaults to	true. Whether or not the previous property has access to unreleased attributes.
* **idp.oidc.subject.algorithm** - String, defaults to SHA. The hash algorithm used when using computed subject IDs
* **idp.oidc.subject.computed** - Bean ID of a ComputedPersistentIdGenerationStrategy, defaults to shibboleth.oidc.subject.ComputedPersistentIdGenerator. May be null, Identifies a strategy plugin to use to generate the first subject identifier for each subject, used to migrate from the computed to stored strategies.
* **idp.oidc.subject.store** - Bean ID of a PersistentIdStore. Ientifies the data store plugin for storage-based strategy for persistent IDs
* **idp.oidc.subject.generator** - Bean ID of a PersistentIdGenerationStrategy, Identifies the strategy plugin for generating subject IDs
* **idp.oidc.subject.salt** - String. A secret salt for the hash when using computed persistent IDs 
* **idp.oidc.subject.dataSource** - Bean ID of a JDBC DataSource. Identifies a data source for storage-based strategy for persistent IDs

## Beans
* **shibboleth.PublicSubjectGenerator** - Generator for creating persistent subject identifier of type public.
* **shibboleth.PairwiseSubjectGenerator** - Generator for creating persistent subject identifier of type pairwise.
* **shibboleth.oidc.subject.ComputedPersistentIdGenerator** - Strategy implementation for generating computed identifier.
* **shibboleth.oidc.subject.StoredPersistentIdGenerato** - Strategy implementation for generating stored identifier.

## Changing the way subject is generated
Some deployment may want to use for instance non-opaque subject value. As the same principles apply here as to persistent saml2 identifier generation it is possible to modify the method subject is generated with. In this example we have edited oidc-subject.xml to generate subject based on email attribute - and this is not endorsement to use email, pick your own attribute that matches the criteria for subject.

Updated oidc-subject.xml. 

    ...    
    <!-- OIDC Subject Generation -->
    <util:list id="shibboleth.SubjectGenerators">
    <!-- If you want to have several different public or pairwise
         generators active you need to have a such activationconditions 
         that only one of the each type is active per request 
        <ref bean="shibboleth.PublicSubjectGenerator"/> 
    -->
        <ref bean="shibboleth.PublicSubjectGenerator.Email" />
        <ref bean="shibboleth.PairwiseSubjectGenerator" />
    </util:list>

    <!-- set email as subject -->
    <bean id="shibboleth.PublicSubjectGenerator.Email" 
        class="net.shibboleth.idp.saml.nameid.impl.AttributeSourcedSAML2NameIDGenerator" 
        p:format="public" 
        p:attributeSourceIds="#{ {'email'} }" />
    ...



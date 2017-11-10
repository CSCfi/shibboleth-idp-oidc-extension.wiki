Subject identifier is generated with mechanism closely related to [Shibboleth Name ID](https://wiki.shibboleth.net/confluence/display/IDP30/NameIDGenerationConfiguration) generation. The subject identifier generation uses [saml2 persistent id generator](https://wiki.shibboleth.net/confluence/display/IDP30/PersistentNameIDGenerationConfiguration) to produce the actual value. Many of the concerns related to generating persistent saml2 identifier applies also to generating oidc subject identifier. Deployer is instructed to read Shibboleth wiki on the matter.

**File(s)**: conf/oidc-subject.xml, conf/oidc-subject.properties

## Overview
Generation of OIDC Subject Identifier is handled by a specific implementation of NameIdentifierGeneration service. 

The oidc-subject.xml file is used to control the generation of subject identifier content. The list contains two predefined generators, one for public subject identifier and one for pairwise. There must not be more than one of each type listed as there is not yet a sensible method to pick the desired one. One such sensible method would be by choosing based on relying party configuration.

The subject type (public, pairwise) is selected based on information provided by the client in registration. If client provides no such information default type public is used.  

## Overriding default subject type.
The target is to have oidc profile configurations that behave for subject identifiers in conformance to specifications by default. It is however possible to deviate from the default.

Following example sets pairwise subject to be used for RP in the case registration metadata contains no information of the requested type. 

    <bean parent="RelyingPartyByName" c:relyingPartyIds="https://rp.example.org">
        <property name="profileConfigurations">
            <list>
                <bean parent="OIDC.SSO" p:securityConfiguration-ref="shibboleth.oidc.DefaultSecurityConfiguration" p:pairwiseSubject="true" />
            </list>
        </property>
    </bean>

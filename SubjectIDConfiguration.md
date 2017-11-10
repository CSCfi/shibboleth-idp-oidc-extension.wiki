Subject identifier is generated with mechanism closely related to [Shibboleth Name ID](https://wiki.shibboleth.net/confluence/display/IDP30/NameIDGenerationConfiguration) generation. The subject identifier generation uses [saml2 persistent id generator](https://wiki.shibboleth.net/confluence/display/IDP30/PersistentNameIDGenerationConfiguration) to produce the actual value. Many of the concerns related to generating persistent saml2 identifier applies also to generating oidc subject identifier. Deployer is instructed to read Shibboleth wiki on the matter.

**File(s)**: conf/oidc-subject.xml, conf/oidc-subject.properties

## EE
The installation uses separate 
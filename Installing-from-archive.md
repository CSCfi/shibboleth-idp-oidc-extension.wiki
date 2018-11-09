## Install the archive

    cd /opt/shibboleth-idp
    tar -xf path/to/idp-oidc-extension-distribution-0.8.0-bin.tar.gz --strip-components=1
    bin/build.sh

## Import global-oidc.xml to global.xml
  
    nano /opt/shibboleth-idp/conf/global.xml

Add following to global.xml:
    
    <!-- oidc extension global bean definitions -->
    <import resource="global-oidc.xml" />

You may also decide to just copy the beans.

## Import credentials-oidc.xml to credentials.xml

    nano /opt/shibboleth-idp/conf/credentials.xml

Add following to credentials.xml:

    <!-- oidc extension default credential definitions -->
    <import resource="credentials-oidc.xml" />

You may also decide to just copy the beans.

## Import services-oidc.xml to services.xml

    nano /opt/shibboleth-idp/conf/services.xml

Add following to services.xml:

    <!-- oidc extension services definitions -->
    <import resource="services-oidc.xml" />

You may also decide to just copy the beans.

## Add oidc-subject.properties and idp-oidc.properties to be included confs in idp.properties

    nano /opt/shibboleth-idp/conf/idp.properties

Modify following in idp.properties:

    idp.additionalProperties=/conf/ldap.properties, /conf/saml-nameid.properties, /conf/services.properties,/conf/authn/duo.properties, /conf/oidc-subject.properties, /conf/idp-oidc.properties

## Generate and set default keys
The default configuration expects to have two keys that we need to generate.

Generate keys to temporay files:    

    java -jar /opt/shibboleth-idp/bin/json-web-key-generator.jar -t RSA -s 2048  -i defaultRSA -p > tmpRSA
    java -jar /opt/shibboleth-idp/bin/json-web-key-generator.jar -t EC -c P-256  -i defaultEC -p > tmpEC

Set RSA privatekey key to from tmpRSA to.

    nano /opt/shibboleth-idp/credentials/idp-signing-rs.jwk
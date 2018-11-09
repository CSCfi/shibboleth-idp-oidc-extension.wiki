## Install the archive

    cd /opt/shibboleth-idp
    tar -xf path/to/idp-oidc-extension-distribution-0.8.0-bin.tar.gz --strip-components=1
    bin/build.sh

### Import global-oidc.xml to global.xml
  
    nano /opt/shibboleth-idp/conf/global.xml

Add following to global.xml:
    
    <!-- oidc extension global bean definitions -->
    <import resource="global-oidc.xml" />

You may also decide to just copy the beans.

### Import credentials-oidc.xml to credentials.xml

    nano /opt/shibboleth-idp/conf/credentials.xml

Add following to credentials.xml:

    <!-- oidc extension default credential definitions -->
    <import resource="credentials-oidc.xml" />

You may also decide to just copy the beans.

### Import services-oidc.xml to services.xml

    nano /opt/shibboleth-idp/conf/services.xml

Add following to services.xml:

    <!-- oidc extension services definitions -->
    <import resource="services-oidc.xml" />

You may also decide to just copy the beans.

### Add oidc-subject.properties and idp-oidc.properties to be included confs in idp.properties

    nano /opt/shibboleth-idp/conf/idp.properties

Modify following in idp.properties:

    idp.additionalProperties=/conf/ldap.properties, /conf/saml-nameid.properties, /conf/services.properties,/conf/authn/duo.properties, /conf/oidc-subject.properties, /conf/idp-oidc.properties

### Generate and set default keys
The default configuration expects to have two keys that we need to generate.

Generate keys to temporay files:    

    java -jar /opt/shibboleth-idp/bin/json-web-key-generator.jar -t RSA -s 2048 -u sig -i defaultRSA -p > tmpRSA
    java -jar /opt/shibboleth-idp/bin/json-web-key-generator.jar -t EC -c P-256 -u sig -i defaultEC -p > tmpEC

Set generated RSA keypair from tmpRSA to idp-signing-rs.jwk. 

    nano /opt/shibboleth-idp/credentials/idp-signing-rs.jwk

    {
    "kty": "RSA",
    "d": "gv7aqFcXV86j... ...l2j013JeSgQ",
    "e": "AQAB",
    "use": "sig",
    "kid": "defaultRSA",
    "n": "pNf03ghVzMAw5sW.. ...RcslgXPqb6VOTJBVw"
    }

Set generated EC keypair from tmpEC to idp-signing-es.jwk. 

    nano /opt/shibboleth-idp/credentials/idp-signing-es.jwk

    {
    "kty": "EC",
    "d": "CO-ctmQcB-hS042i2omOIPpaaAaKkBAU6s_v4W09oA0",
    "crv": "P-256",
    "use": "sig",
    "kid": "testkeyES",
    "x": "2uzfE1oK0cf1_c11SFc9vFdGLnJoH3e0AKTrGPAmUis",
    "y": "14410NGKqwLM58b26ZcvGOruFixpHt_SJTw8I5wwgLQ",
    "alg": "ES256"
    }

### Restart
Now you should be able to restart shibboleth idp without any errors. 

### Publish keyset and openid configuration 
Folder 
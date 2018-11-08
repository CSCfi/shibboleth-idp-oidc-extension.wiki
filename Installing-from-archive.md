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
    
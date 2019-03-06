**Current File(s)**: conf/logback.xml

**Format**: Native Spring

## Overview
Both incoming and outgoing OpenID Connect messages can be logged using Logback logger.


## Configuration
Add the following lines to _logback.xml_ with your preferred logging level. 


    <!-- Log incoming OIDC messages -->
    <logger name="org.geant.idpextension.oidc.decoding.impl" level="DEBUG" />
    <!-- Log outgoing OIDC messages -->
    <logger name="org.geant.idpextension.oidc.encoding.impl" level="DEBUG" />

**Current File(s)**: conf/idp.properties, jetty-config

## Overview

Together with the correct servlet container settings, the OIDC plugin offers building blocks for supporting some of the features defined at [OpenID Connect Disovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) specification. This page describes one example configuration with Jetty.

## WebFinger (OP Issuer Discovery)

The _flows/oidc/webfinger_ -directory contains a simplified flow for WebFinger. It does not have any input validation features: it responds with a reference to the OIDC issuer for all the valid requests with _rel_ -parameter corresponding to `http://openid.net/specs/connect/1.0/issuer`. The _resource_ -paramater in the request is not currently verified or exploited in any way.

### Jetty Configuration

The rewrite handler needs to be enabled for Jetty. It must be configured to route /.well-known/webfinger -requests to /idp/profile/oidc/webfinger. It can be achieved for instance with the following jetty_base/jetty-rewrite.xml:

    <Configure id="Server" class="org.eclipse.jetty.server.Server">
        <Get id="oldhandler" name="handler"/>
        <Set name="handler">
         <New id="Rewrite" class="org.eclipse.jetty.rewrite.handler.RewriteHandler">
          <Set name="handler"><Ref id="oldhandler"/></Set>
          <Set name="rewriteRequestURI">true</Set>
          <Set name="rewritePathInfo">false</Set>
          <Set name="originalPathAttribute">requestedPath</Set>
          <Call name="addRule">
            <Arg>
              <New class="org.eclipse.jetty.rewrite.handler.RewritePatternRule">
                <Set name="pattern">/.well-known/webfinger</Set>
                <Set name="replacement">/idp/profile/oidc/webfinger</Set>
              </New>
            </Arg>
          </Call>
         </New>
        </Set>
    </Configure>

### Example sequence

The request: 

    https://192.168.0.150/.well-known/webfinger?resource=acct%3Ajoe%40192.168.0.150&rel=http%3A%2F%2Fopenid.net%2Fspecs%2Fconnect%2F1.0%2Fissuer

The response

    HTTP/1.1 200 OK
    Set-Cookie: JSESSIONID=node0qfvgrby0j9le95rb2319m6mg1.node0;Path=/idp;Secure
    Cache-Control: no-store
    Content-Type: application/jrd+json;charset=utf-8
    Content-Length: 130
    Server: Jetty(9.4.2.v20170220)
    
    {"subject":"acct:joe@192.168.0.150","links":[{"rel":"http://openid.net/specs/connect/1.0/issuer","href":"https://192.168.0.150"}]`
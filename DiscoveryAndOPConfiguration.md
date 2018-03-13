**Current File(s)**: conf/idp.properties, jetty-config

## Overview

Together with the correct servlet container settings, the OIDC plugin offers building blocks for supporting some of the features defined at [OpenID Connect Disovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) specification. This page describes one example configuration with Jetty.

## WebFinger (OP Issuer Discovery)

The _flows/oidc/webfinger_ -directory contains a simplified flow for WebFinger. It does not have any input validation features: it responds with a reference to the OIDC issuer for all the valid requests with _rel_ -parameter corresponding to `http://openid.net/specs/connect/1.0/issuer`. The _resource_ -paramater in the request is not currently verified or exploited in any way.

### Servlet Container Configuration

The servlet container must be configured to route _/.well-known/webfinger_ -requests to the _/idp/profile/oidc/webfinger_ endpoint.

In Jetty, this can be achieved for instance by enabling the [rewrite handler](http://www.eclipse.org/jetty/documentation/9.3.x/rewrite-handler.html) and configuring _jetty-rewrite.xml_ in the following way:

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
    
    {"subject":"acct:joe@192.168.0.150","links":[{"rel":"http://openid.net/specs/connect/1.0/issuer","href":"https://192.168.0.150"}]

## OpenID Provider Metadata

The default installation includes a template _openid-configuration_ -file in the static/.well-known directory. That should be configured to exists in the endpoint consisting of the OP issuer and _/.well-known/openid-configuration_ -postfix (e.g. `https://192.168.0.150/.well-known/openid-configuration`).

Currently the file must be manually updated to correspond to the configuration in other files (_conf/idp.properties_, _conf/attribute-resolver.xml_, etc..). The standard contents of the metadata file is specified [here](https://openid.net/specs/openid-connect-discovery-1_0.html#ProviderMetadata).

### Servlet Container Configuration

The servlet container should add `Content-Type: application/json` -header when responding with the openid-configuration. In Jetty, this can be achieved for instance by enabling [rewrite handler](http://www.eclipse.org/jetty/documentation/9.3.x/rewrite-handler.html) and configuring _jetty-rewrite.xml_ in the following way:

<?xml version="1.0"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure.dtd">

<!-- =============================================================== -->
<!-- Mixin the RewriteHandler                                        -->
<!-- =============================================================== -->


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
              <New class="org.eclipse.jetty.rewrite.handler.HeaderPatternRule">
                <Set name="pattern">/.well-known/openid-configuration</Set>
                <Set name="name">Content-Type</Set>
                <Set name="value">application/json</Set>
              </New>
            </Arg>
          </Call>
         </New>
        </Set>
    </Configure>

### Example openid-configuration

The example configuration below describes the default configuration.

    {
     "issuer": "https://192.168.0.150",
     "authorization_endpoint": "https://192.168.0.150/idp/profile/oidc/authorize",
     "registration_endpoint": "https://192.168.0.150/idp/profile/oidc/register",
     "token_endpoint": "https://192.168.0.150/idp/profile/oidc/token",
     "userinfo_endpoint": "https://192.168.0.150/idp/profile/oidc/userinfo",
     "jwks_uri": "https://192.168.0.150/oidc/keyset.jwk",
     "response_types_supported": [
      "code",
      "id_token",
      "token id_token",
      "code id_token",
      "code token",
      "code token id_token"
     ],
     "subject_types_supported": [
      "public",
      "pairwise"
     ],
     "grant_types_supported": [
      "authorization_code",
      "implicit"
     ],
     "id_token_signing_alg_values_supported": [
      "RS256"
     ],
     "token_endpoint_auth_methods_supported": [
      "client_secret_basic",
      "client_secret_post",
      "client_secret_jwt",
      "private_key_jwt"
     ],
     "request_parameter_supported": false,
     "request_uri_parameter_supported": false,
     "require_request_uri_registration": false,
     "request_uri_parameter_supported": false,
     "scopes_supported": [
      "openid",
      "profile",
      "email",
      "address",
      "phone",
      "info"
     ],
     "claims_supported": [
      "aud",
      "acr",
      "exp",
      "iat",
      "iss",
      "sub",
      "eduPersonPrincipalName",
      "eduPersonAffiliation",
      "mail"
     ]
    }
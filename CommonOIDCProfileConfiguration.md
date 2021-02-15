**Current File(s)**: conf/oidc-relying-party.xml, conf/relying-party.xml

**Format**: Native Spring

The following configuration options can be used for OIDC core/SSO and dynamic registration profile configurations:

* _authorizationCodeFlowEnabled_ (Predicate&lt;ProfileRequestContext&gt;): Whether to enable authorization code flow. Default: true.

* _hybridFlowEnabled_ (Predicate&lt;ProfileRequestContext&gt;): Whether to enable hybrid flow. Default: true.

* _implicitFlowEnabled_ (Predicate&lt;ProfileRequestContext&gt;): Whether to enable implicit flow. Default: true.

* _refreshTokensEnabled_ (Predicate&lt;ProfileRequestContext&gt;): Whether to enable refresh tokens support. Default: true.

* _tokenEndpointAuthMethods_ (Collection&lt;String&gt;): The comma-separated list of supported _token_endpoint_auth_method_s for this profile. Default: _client_secret_basic_,_client_secret_post_,_client_secret_jwt_,_private_key_jwt_. Can be configured with _idp.oidc.dynreg.tokenEndpointAuthMethods_ and _idp.oidc.tokenEndpointAuthMethods_ -properties in conf/idp.properties for both dynamic registration and SSO profiles.

(Migrated)
### Overview
The **OAUTH2.Revocation** [[profile configuration|ProfileConfigurations]] bean enables support for oauth2 token revocation endpoint.

**File(s)**: conf/relying-party.xml

### Configuration

* **tokenEndpointAuthMethods** of type Collection&lt;String&gt;: The comma-separated list of supported _token_endpoint_auth_method_s_ for this profile. Default: _client_secret_basic_,_client_secret_post_,_client_secret_jwt_,_private_key_jwt_. Can be configured with _idp.oidc.tokenEndpointAuthMethods_ -propertiy in _conf/idp.properties_.

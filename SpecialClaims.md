Some claims are always returned, regardless of attribute filtering rules. These claims are also such that you should not define a attribute resolver for.

### Mandatory claims always set to id token.
* **aud**
* **iss**
* **sub**
* **iat**
* **exp**
* **nonce**, if included in authentication request.

### Claims always set to id token.
ACR and Authentication Time are always set to id token. Specification does not mandate this.
* **acr**
* **auth_time**

### Mandatory claims always set to userinfo response.
* **sub**

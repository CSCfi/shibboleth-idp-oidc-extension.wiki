### Special Claims
Some claims are always returned, regardless of attribute filtering rules. These claims are also such that you should not define a attribute resolver for.

#### Mandatory claims for id token
* **aud**, is always returned in id token.
* **iss**, is always returned in id token.
* **sub**, is always returned in id token.
* **iat**, is always returned in id token.
* **exp**, is always returned in id token.
* **nonce**, is always returned in id token if included in authentication request.

#### Always also included
ACR and Authentication Time are always set to id token. Specification does not mandate this.
* **acr**, is always returned in id token.
* **auth_time**, is always returned in id token.

#### Mandatory claims for user info response.
* **sub**, is always returned in user info response.

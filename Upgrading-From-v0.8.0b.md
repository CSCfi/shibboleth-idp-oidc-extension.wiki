There are few things to consider when upgrading from v0.8.0b to v1.0.0. 

* Remove v0.8.0b binaries from _edit-webapp/WEB-INF/lib_ before rebuilding the war.
* If you have modified any of the v0.8.0b configuration files you need to back up those and merge back after extracting the archive. 
* Remove directories _/opt/shibboleth-idp/flows/oidc_ and _/opt/shibboleth-idp/flows/oauth2_ before extracting the archive. The flows have been refactored.
* Keyset is now published by the extension itself. See the new provided openid-configuration template for the new endpoint. This new endpoint must be included also in the relying-party.xml

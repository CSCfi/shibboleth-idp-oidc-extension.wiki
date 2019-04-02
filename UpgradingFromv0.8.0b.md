When upgrading from v0.8.0b version to v1.0.0 there are few extra things to consider.

* Before extracting the archive, remove directories _/opt/shibboleth-idp/flows/oidc_ and _/opt/shibboleth-idp/flows/oauth2_. The flows have been refactored.
* If you have made changes to oidc configuration files, take a backup before extracting archive and merge the changes back afterwards.  
* Before rebuilding the war, remove v0.8.0b binaries from _/opt/shibboleth-idp/edit-webapp/WEB-INF/lib/_.
* Key set is now automatically published. See the provided openid-configuration example for the location. 

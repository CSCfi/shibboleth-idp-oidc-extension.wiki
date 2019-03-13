**Current File(s)**: conf/credentials-oidc.xml

## Overview

The **OIDC.Keyset** profile configuration bean enables support for publishing credentials as a keyset. The credentials to be published are in defined in credentials-oidc.xml, by default the credentials used by default security configuration. 

## Activation

The following example enables this profile with default settings for all clients that are able to access this server's _/idp/profile/oidc/keyset_ -endpoint. This snippet must be included in the _conf/relying-party.xml_.

    <bean id="shibboleth.UnverifiedRelyingParty" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                <bean parent="OIDC.Keyset" />
            </list>
        </property>
    </bean>





**Current File(s)**: conf/credentials-oidc.xml

## Overview

The **OIDC.Keyset** [[profile configuration|ProfileConfigurations]] bean enables support for publishing credentials as a keyset. The credentials to be published are in defined in credentials-oidc.xml, by default the credentials used by default security configuration. 

## Activation

The following example enables this profile for clients to access it in this server's _/idp/profile/oidc/keyset_ -endpoint. This example must be applied in the _conf/relying-party.xml_.

    <bean id="shibboleth.UnverifiedRelyingParty" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                ... 
                <bean parent="OIDC.Keyset" />
                ...
            </list>
        </property>
    </bean>


(Migrated)
### Overview
The **OIDC.UserInfo** [[profile configuration|ProfileConfigurations]] bean enables support for oidc userinfo endpoint.

**File(s)**: conf/relying-party.xml

### Activation

The following example enables this profile for clients to access it in this server's _/idp/profile/oidc/userinfo_ -endpoint. This example must be applied in the _conf/relying-party.xml_.

    <bean id="shibboleth.DefaultRelyingParty" p:responderIdLookupStrategy-ref="profileResponderIdLookupFunction" parent="RelyingParty">
        <property name="profileConfigurations">
            <list>
                ...
                <bean parent="OIDC.UserInfo"/>
                ...
            </list>
        </property>
    </bean>

(Migrated)
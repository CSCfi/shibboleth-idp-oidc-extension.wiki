For basic attribute filtering you should refer to Shibboleth IdP 3 [AttributeFilterConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/AttributeFilterConfiguration). Here we document the additional components provided by shibboleth oidc extension.

## OIDC extension RuleTypes for [AttributeFilterPolicyConfiguration](https://wiki.shibboleth.net/confluence/display/IDP30/AttributeFilterPolicyConfiguration)

* [[oidcext:OIDCScope|oidcext:OIDCScope]], PolicyRule for comparing the scope values of the authentication request to a string. 

## Example
`<!-- This demonstrates a rule that releases a claim in response to all oidc 
		authentication requests -->
	<AttributeFilterPolicy id="ALL_OPENID_CLIENTS">
		<PolicyRequirementRule xsi:type="oidcext:OIDCScope"
			value="openid" />
		<AttributeRule attributeID="eduPersonPrincipalName">
			<PermitValueRule xsi:type="ANY" />
		</AttributeRule>
	</AttributeFilterPolicy>

	<!-- This demonstrates a rule that releases claims in response to oidc authentication 
		request of demo_rp with requested scope info -->
	<AttributeFilterPolicy id="DEMO_RP_SCOPE_INFO">
		<PolicyRequirementRule xsi:type="AND">
			<Rule xsi:type="Requester" value="demo_rp" />
			<Rule xsi:type="oidcext:OIDCScope" value="info" />
		</PolicyRequirementRule>
		<AttributeRule attributeID="age">
			<PermitValueRule xsi:type="ANY" />
		</AttributeRule>
		<AttributeRule attributeID="eduPersonAffiliation">
			<PermitValueRule xsi:type="ANY" />
		</AttributeRule>
		<AttributeRule attributeID="mail">
			<PermitValueRule xsi:type="ANY" />
		</AttributeRule>
	</AttributeFilterPolicy>
`

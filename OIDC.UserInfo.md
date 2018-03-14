### Overview
The **OIDC.UserInfo** [[profile configuration|ProfileConfigurations]] bean enables support for oidc userinfo endpoint.

**File(s)**: conf/relying-party.xml

### Configuration

* **pairwiseSubject** of type Predicate&lt;ProfileRequestContext&gt; defaulting to false. Used to determine if default subject should be pairwise if type is not set in registration information.


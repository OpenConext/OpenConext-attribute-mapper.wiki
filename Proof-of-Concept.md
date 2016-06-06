The Attribute Mapper in the PoC setup requires configuration and additional services deployed before a successful demo is possible. 

### Required components / services
The following services need to be deployed and configured correctly in the service registry:
* [EngineBlock 5.x branch with attribute aggregation feature](https://github.com/OpenConext/OpenConext-engineblock/tree/5.x-dev)
* [Attribute Aggregation](https://github.com/OpenConext/OpenConext-attribute-aggregation)
* [PDP Authz](https://github.com/OpenConext/OpenConext-pdp)
* [eduProxy SP](https://github.com/OpenConext/OpenConext-eduproxy)
* [iDIN IdP](https://idin.surfconext.nl/saml2/idp/metadata.php)
* [Attribute Mapper](https://github.com/OpenConext/OpenConext-attribute-mapper)

### Configuration of the eduProxy SP in the service registry
Ensure the eduProxy SP is configured for attribute aggregation and authorization policy enforcement by enabling the following checks in [service registry]((https://serviceregistry.test2.surfconext.nl/)):
* coin:attribute_aggregation_required
* coin:policy_enforcement_decision_required

Ensure the eduProxy SP can only access the iDIN IdP and vice versa. Ensure the eduProxy receives the `urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified` nameID and add `https://eduproxy.test2.surfconext.nl/saml/SSO` as the AssertionConsumerService.

### Attribute Aggregation
Add an [attribute aggregation](https://aa.test2.surfconext.nl) for the eduProxy SP and at a minimal add the iDIN Attribute Authority with all attributes. 

### PDP Authorization
Add a [PDP Policy Authorization](https://pdp.test2.surfconext.nl) for the eduProxy  and iDIN IdP that requires the attribute `urn:mace:dir:attribute-def:isMemberOf` with value `surf.nl` to be present. Use the default Permit setting and add the `https://attribute-mapper.test2.surfconext.nl` URL to the meaningful error description.

### eduProxy
The eduProxy has a [test endpoint](https://eduproxy.test2.surfconext.nl/test) that will trigger an SAML Authn request to the configured IdP (e.g. SURFconext). The aggregated email address is shown with all other SAML attributes.

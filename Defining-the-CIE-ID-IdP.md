Keycloak is running and the CIE ID provider is loaded. Now it's time to create a new CIE ID Identity Provider from the publicly available metadata documents. There are two metadata sets, one for the Testing environment and another for Production:

**Testing**: https://preproduzione.idserver.servizicie.interno.gov.it/idp/shibboleth?Metadata  
**Production**: https://idserver.servizicie.interno.gov.it/idp/shibboleth?Metadata

Choose the one corresponding to the environment you want to set up, then:

* In the `Identity Providers` configuration, click on `Add provider`, then `CIE ID`;
* In the `Add Identity Provider` page, scroll to the bottom and `Import from URL` the provider metadata 
from one of the links mentioned above. Click on the `Import` button;
* Most of the fields will be filled in automatically - we'll now take care of the remaining ones.

### Main section
  * **Alias**: enter a name for the provider.  
    _TIP: since it will be used as an URL component, avoid entering space characters_;
  * **Trust Email**: set to `ON`;
  * **Sync Mode**: set to `Force`. This setting always updates the user data in Keycloak with the latest from the CIE ID IdP;

### SAML Config section
  * **Service Provider Entity ID**: set to the Entity ID you want to use to identify your Service Provider;
    _TIP: While the Service Provider Entity ID has to be an URI, there is no need for it to be a real, working internet address. It is just an identifier for your organization Service Provider. Make sure to choose it wisely, as it can't be changed once it has been shared with the federation;_
  * **NameID Policy Format**: Set to `urn:oasis:names:tc:SAML:2.0:nameid-format:transient`
  * **Principal Type**: set to `Attribute [Name]`;
  * **Principal Attribute**: appears when `Principal Type` is set. Set it to `fiscalNumber`;
  * **Want AuthnRequests Signed**: set to `ON`;
  * **Want Assertions Signed**: set to `ON`;
  * **Validate Signature**: set to `ON`;
  * **Sign Service Provider Metadata**: set to `ON`;
  * **SAML Signature Key Name**: set to `None`;
  * **Attribute Consuming Service Index**: set to `1`. This corresponds to the index of the Attribute Consuming Service defined in your SP metadata - if you have more than one, you can change it to the value you need.

The next attributes are used to automatically populate the SAML SP metadata document. If you plan on handcrafting your metadata document there is no need to fill them, but I strongly suggest to set them in order to have an automatically-built guideline for your customization.

  * **Attribute Consuming Service Names**: Comma separated list of localized service names. Each string should be entered in the format `<locale>|<text>`, i.e. `en|Online services,it|Servizi online`;
  * **Organization Names**, **Organization Display Names**, **Organization URLs**: Localized data for the organization, same format as above;

### Requested AuthnContext Constraints section
Here you can specify which SPID Level you want to request to the IdP:

  * **Comparison**: set to `Minimum` or `Exact` depending on your needs;
  * **AuthnContext ClassRefs**: enter - in order from the most preferred to the least preferred - one or more of the SPID Authentication Level classes. Valid values are:  
    * `https://www.spid.gov.it/SpidL3`
    * `https://www.spid.gov.it/SpidL2`
    * `https://www.spid.gov.it/SpidL1`

    _TIP: Remember to click the `+` symbol after adding an element, otherwise it won't be saved!_

Now we are ready to [[define the attribute mappings|Mapping-CIE-ID-attributes]].
This task is much easier for CIE ID than it is for its SPID counterpart, because we only have to deal with a single IdP and because the attribute set is much more restricted.

The idea is that we have to tell Keycloak how to store the CIE ID attributes in its local user representation.
There is no one-size-fits-all way to do that, but I'll share the way I do it. Feel free to change this
strategy to fit your needs - just be consistent and look out for typos.

In the CIE ID Identity Provider settings, click on the `Edit` button and go to the `Mappers` tab. We'll have to create
a new Mapper for each attribute we want to import.

## User Name attribute
We'll start with the `User Name` attribute. Click on the `Create` button and set the following attributes:

| Name      | Mapper Type                       | Template                  |
|-----------|-----------------------------------|---------------------------|
| User Name | CIE ID Username Template Importer | ${ATTRIBUTE.fiscalNumber} |

This setup means that all CIE ID users will have their username set to their `fiscalNumber` SAML assertion 
value, lowercased according to the Keycloak convention (e.g. `tinit-jpqvqn30s18x699c`).

## Basic attributes
First Name and Last Name are essential to identify the user and should be mapped to special
Keycloak attributes. Use the following table as a reference for the two required mappers:

| Name       | Mapper Type               | Attribute Name | User Attribute Name |
|------------|---------------------------|----------------|---------------------|
| First Name | CIE ID Attribute Importer | name           | firstName           |
| Last Name  | CIE ID Attribute Importer | familyName     | lastName            |

## Other attributes
All of the other CIE ID attributes are optional and follow the same convention. I'll leave the 
mapping table here for sake of consistency:

| Name            | Mapper Type             | Attribute Name   | User Attribute Name   |
|-----------------|-------------------------|------------------|-----------------------|
| Tax Id          | SPID Attribute Importer | fiscalNumber     | spid-fiscalNumber     |
| Date of Birth   | SPID Attribute Importer | dateOfBirth      | spid-dateOfBirth      |

Once mappings have been created for all of the desidered attributes, we have to [[generate the SP metadata document|Generating-SP-metadata]] to start the onboarding process with the CIE ID federation.
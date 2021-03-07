## Prerequisites
In order to setup the CIE ID provider, you will need:

* A working installation of Keycloak version 12.0.0+.
* The compiled module of this Keycloak CIE ID Provider.

## Installation
This provider should be deployed as a module, i.e. copied under `{$KEYCLOAK_PATH}/standalone/deployments/`, 
with the right permissions. Keycloak will take care of loading the module, no restart needed.

I suggest using the install command in order to copy the archive with the correct user and group permissions:

```
sudo install -C -o keycloak -g keycloak target/cieid-provider.jar /opt/keycloak/standalone/deployments/
```

Make sure the paths and user/group names are correct for your system.

Keycloak will automatically load the module in a couple of seconds. To verify that the module is loaded and
active, open the Keycloak admin console and access the `Identity Providers` section. Choose the `Add provider`
dropdown and you will find the `CIE ID` entry.

Once the module is ready, you can proceed to [[define the CIE ID IdP|Defining-the-CIE-ID-IdP]].
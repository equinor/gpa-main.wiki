# Deploy to radix

Quick how-to for radix setup.

## Getting access

https://www.radix.equinor.com/guides/getting-started/#getting-access

## Setup application

Follow instructions here: https://console.playground.radix.equinor.com/applications/new

This is the result: https://console.playground.radix.equinor.com/applications/neqsim

Use idweb to limit access to application configuration (AD group: fg_neqsim-devs). Linked in the page above.

### Radix configuration

Create a radixconfig.yaml: https://www.radix.equinor.com/docs/reference-radix-config/

### Application/environment configuration

We are using environment variables to configure the application. This is done by use of secrets in [radixconfig.yaml](https://github.com/equinor/neqsimweb2/blob/master/radixconfig.yaml). After triggering first build in radix we can enter these values in the radix console.

As this configuration is per environment, we configure database settings here so that we can use different databases for dev, test and prod environments.

## External resources (postgres in our case)

- Use omnia to get a resource group in Azure: https://docs.omnia.equinor.com/products/apps/overview/

  Link to portal for ordering resource group: https://omniaportal.azurewebsites.net/Onboarding

- Create resource within the resource group through Azure portal: https://portal.azure.com
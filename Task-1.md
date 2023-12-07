# Task 1: Get familiar with the search DTR-APIs.

## 1. Get sled Shell from provider-oem-dtr-1
1. Call the `<provider-oem-dtr-1>/api/v3.0/shell-descriptors/<encoded_shellId>` to get the sled-shell.
    1. Take a look into the submodel descriptors of the returned sled-shell.
2. Call the href of returned submodel descriptors to get BOM Data
    1. Take a look at the response. The response includes a list of partIds.

## 2. Get shell for chassis from Provider-dtr-1A
1. Choose the partId of chassis from the previous call.
2. Call the lookup API with the specificAssetId: `<Provider-dtr-1A>/api/v3.0/lookup/shells?assetIds=[{"name":"partId","value":"chassis-id-1"}]`
    1. If successful, the response includes the shellId of the chassis shell.
3. Call the `<provider-dtr-1A>/api/v3.0/shell-descriptors/<encoded_shellId>` to get the shell for the chassis.
    1. Take a look into the submodel descriptors of the returned sled-shell.
4. Call the href of returned submodel descriptors to get PCF Data
    1. Take a look at the response. The response includes the PCF data for the chassis.

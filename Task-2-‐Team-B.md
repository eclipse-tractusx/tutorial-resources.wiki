# Task 1: Get familiar with the create DTR-APIs

Team B interacts as `provider-dtr-1B` and delivers the following components:
- Braking-system (Shell already exists)
- Steering (Shell needs to be created)

| Digital Twin Registry | URL                                                        | BPN (add as Edc-Bpn Header) |
|-----------------------|------------------------------------------------------------|-----------------------------|
| Provider-dtr-1B       | https://provider-dtr-tier1B.dev.demo.catena-x.net/registry | BPN_PROVIDER_1B             |

## 1. Create Shell for the component steering

Based on AAS 3, create a new shell in the digital twin registry for the component steering, including the following data. Use the provided Postman collection [here](https://github.com/eclipse-tractusx/sldt-digital-twin-registry/tree/main/docs/development/postman).

- Use the above BPN in the API header (Edc-Bpn) to act as the owner of the digital twin registry. This header needs to be sent on every API call to the digital twin registry.
- Use shellId: `5aaed5a5-e885-424d-9cfb-72479d93357a`
- To make the shell searchable for other participants, add at least the following `specificAssetId` in the `specificAssetIds` list:

```json
{
  "name": "partId",
  "value": "steering-id-1",
  "externalSubjectId": {
    "type": "ExternalReference",
    "keys": [
      {
        "type": "Property",
        "value": "BPN_PROVIDER_OEM"
      },
      {
        "type": "Property",
        "value": "BPN_PROVIDER_1A"
      },
      {
        "type": "Property",
        "value": "BPN_PROVIDER_1B"
      },
      {
        "type": "Property",
        "value": "BPN_PROVIDER_1C"
      }
    ]
  }
}
```
- includes following submodeldescriptor:
  - Use submodelDescriptors id: `d871ca4d-4374-4b9a-9e19-3bfa4d6540c7`
  - Use the value `urn:bamm:io.catenax.pcf:4.0.1#Pcf` in semanticId
  - The shell must include a submodelDescriptors. The URL for returning steering pcf data is: https://dec-reg-submodel.dev.demo.catena-x.net/submodel/pcf/d871ca4d-4374-4b9a-9e19-3bfa4d6540c7

## 2. Search via defined specificAssetId the steering shell
1. Call the lookup shell with the above defined specificAssetId (name=partId, value: steering-id-1)
   1. If successful, the response includes the shellId
2. Call the shell-descriptors with the encoded shellId
   1. If successful, the response includes the created shell with submodelDescriptor from previous step
   2. Call the submodelserver (href)
      1. If successful, the response includes the pcf data for steering.
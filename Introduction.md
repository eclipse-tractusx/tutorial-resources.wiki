# Usecase
Creating shells (digital twins) for sled components

## Introduction

### Goal
The scope of this workshop is to build digital twins that represent a sled and retrieve PCF (Product Carbon Footprint) Data from each individual component.

### technical requirements
four environments exists and each environment includes one digital twin registry.
  * digital twin Registry

#### Digital Twin Registry Information

| Name of Digital Twin Registry | Instance URL         | Tier     | BPN              | Responsible Component    |
|-------------------------------|----------------------|----------|------------------|--------------------------|
| Team OEM (provider-oem-dtr-1) | https://provider-dtr-oem.dev.demo.catena-x.net/registry | Tier OEM | BPN_PROVIDER_OEM | Sled                     |
| Team A (Provider-dtr-1A)      | https://provider-dtr-tier1a.dev.demo.catena-x.net/registry | Tier 1A  | BPN_PROVIDER_1A  | Chassis, Spotlight       |
| Team B (Provider-dtr-1B)      | https://provider-dtr-tier1b.dev.demo.catena-x.net/registry | Tier 1B  | BPN_PROVIDER_1B  | Braking-system, Steering |
| Team C (Provider-dtr-1C)      | https://provider-dtr-tier1c.dev.demo.catena-x.net/registry | Tier 1C  | BPN_PROVIDER_1C  | Sled-runners, Seat       |

## Live Demo
Following data is available in the provided digital twin registries: 

| Digital Twin Registry         | Available Shell                                                                                                                          | Available Submodel Descriptors                                                                                          |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Team OEM (provider-oem-dtr-1) | Sled Shell<br/>shellId:c931c4ea-c552-470f-80a2-a4ea9e5364dc<br/>idShort:turbo-sled                                                       | Submodeldescriptor: BOM<br/>model:bom_as_specified<br/>id:d8b50cad-041a-4ec8-bd4b-3d79be00456b<br/>idShort:bom-as-build |
| Team A (Provider-dtr-1A)      | Chassis Shell<br/>shellId:12411f9a-0d5b-4771-bd8f-018974d57da2<br/>specificAssetId: partId=chassis-id-1<br/>idShort:sled-chassis         | Submodeldescriptor: PCF<br/> model:pcf<br/>id:c38ad782-b56a-4f38-bcf5-8b7cfdaa1475<br/>idShort:pcf                      |
| Team B (Provider-dtr-1B)      | Braking-system<br/>shellId:ae4181e6-d23f-485b-aa53-aff20a1923a1<br/>specificAssetId: partId=braking-id-1<br/>idShort:sled-braking-system | Submodeldescriptor: PCF<br/> model:pcf<br/>id:55a9d023-5d2a-471b-95cb-60fbe14c2f55<br/>idShort:pcf                      |
| Team C (Provider-dtr-1C)      | Sled-runners<br/>shellId:265be332-d266-4e43-b35f-d1604a5b9bc1<br/>specificAssetId: partId=runner-id-1<br/>idShort:sled-runner            | Submodeldescriptor: PCF<br/> model:pcf<br/>id:f5d2aea0-c86e-4d25-8763-824399494cac<br/>idShort:pcf                      |


Following mock submodelserver are available:

| Type               | Submodel endpoint | Response |
|--------------------|-------------------|----------|
| BOM                | https://dec-reg-submodel.dev.demo.catena-x.net/submodel/bom/d8b50cad-041a-4ec8-bd4b-3d79be00456b                  |          |
| PCF Chassis        | https://dec-reg-submodel.dev.demo.catena-x.net/submodel/pcf/c38ad782-b56a-4f38-bcf5-8b7cfdaa1475                  |          |
| PCF Runner         | https://dec-reg-submodel.dev.demo.catena-x.net/submodel/pcf/f5d2aea0-c86e-4d25-8763-824399494cac                  |          |
| PCF Braking-system | https://dec-reg-submodel.dev.demo.catena-x.net/submodel/pcf/55a9d023-5d2a-471b-95cb-60fbe14c2f55                  |          |
| PCF Spotlight      | https://dec-reg-submodel.dev.demo.catena-x.net/submodel/pcf/02b8ea4d-7d21-4e15-9e4b-73cbd4a8eaf7                  |          |
| PCF Steering       | https://dec-reg-submodel.dev.demo.catena-x.net/submodel/pcf/d871ca4d-4374-4b9a-9e19-3bfa4d6540c7                 |          |
| PCF Seat           | https://dec-reg-submodel.dev.demo.catena-x.net/submodel/pcf/81a1f5cd-25c1-41e1-a680-d10543ab9e2a                  |          |


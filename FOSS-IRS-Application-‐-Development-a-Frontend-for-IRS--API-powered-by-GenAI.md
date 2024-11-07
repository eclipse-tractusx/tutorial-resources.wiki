# WIP WIP WIP WIP  WIP WIP  WIP WIP  WIP WIP  WIP WIP  WIP WIP  WIP WIP  WIP WIP  WIP WIP  WIP WIP  WIP WIP  WIP WIP  WIP 

## Table of Contents

- [What is this challenge about?](#what-is-this-challenge-about)
- [Surrounding Conditions](#surrounding-conditions)
- [How to prepare for the challenge](#how-to-prepare-for-the-challenge)
- [Questions and Answers](#questions-and-answers)


## What is this challenge about?

This challenge focuses on developing a web client, powered by GenAI, for interacting with the IRS and visualizing asset relationships according to Catena-X standards.
The challenge mainly relates to the Industry Core IC ( [CX-0127 Part Instance 2.0.0](https://catenax-ev.github.io/docs/standards/CX-0127-IndustryCorePartInstance) ) standard. 

### Challenge 1: 
    
Build a GenAI powered web client frontend, integrate it with the IRS, initiate IRS jobs, and display responses (JobResponses) in the UI.

### Challenge 2: 
Extract and structure twin relationships between companies, displaying asset identifiers and connections in a graph view.

### Challenge 3: 
Enrich the visualization with detailed Industry Core aspects (such as [JIS (JustInSequence)](https://github.com/eclipse-tractusx/sldt-semantic-models/blob/main/io.catenax.just_in_sequence_part/3.0.0/gen/JustInSequencePart.json), [SerialPart](https://github.com/eclipse-tractusx/sldt-semantic-models/blob/main/io.catenax.serial_part/3.0.0/gen/SerialPart.json), and [Batch](https://github.com/eclipse-tractusx/sldt-semantic-models/blob/main/io.catenax.batch/3.0.0/gen/Batch.json)), providing comprehensive insight into asset relationships.

This challenge offers an opportunity to work and understand core concepts with C-X standards and data visualization in asset tracking.
This challenge aims to demonstrate the ease and potential of generating business value and benefits through contributions to an open-source application, highlighting both the simplicity and satisfaction that can be achieved in this collaborative process.


## Surrounding Conditions 
- [IRS Repository](https://github.com/eclipse-tractusx/item-relationship-service)
- [IRS OpenAPI](https://eclipse-tractusx.github.io/item-relationship-service/docs/swagger-ui/index.html)
- [ARC42 architectural documentation](https://eclipse-tractusx.github.io/item-relationship-service/docs/#_architecture_documentation_arc42)
- [Administration Guide](https://eclipse-tractusx.github.io/item-relationship-service/docs/#_administration_guide)
- [Tutorial resources](TODO)

## How to prepare for the challenge
- Ensure that your DEV machine has at least 16 GB of RAM as well as a quad-core CPU
- Install your favorite IDE to your local DEV machine
- Ensure that you have access to your GitHub account
- Install [Insomnia REST](https://insomnia.rest/download) on your local machine
- Polish up on [OpenAPI3.1.0](https://swagger.io/specification/) and frontend web libraries like React, Angular Framework, Node,js, etc.
- Familiarize yourself with the [IRS OpenAPI](https://eclipse-tractusx.github.io/item-relationship-service/docs/swagger-ui/index.html)
- Choose your favorite LLM and the GenAI client to be used (GPT-4o,Llama, RoBERTa), (ChatGPT, Tabnine)
- Familiarize yourself with the MUST [CX-0127 Industry Core: Part Instance 2.0.0](https://catenax-ev.github.io/docs/standards/CX-0127-IndustryCorePartInstance) and OPTIONAL [CX-0126 Industry Core: Part Type 2.0.0](https://catenax-ev.github.io/docs/standards/CX-0126-IndustryCorePartType)

## Questions and Answers
|-|-|
|Why is this event a challenge and not a workshop?|Within a workshop we would show you how to deploy a working DCM FOSS application and give you suggestions on how to utilize it for your business processes. Within this challenge we are working on fixing or rather upgrading DCM FOSS so we may conduct a workshop at the third community days.|
|Whats the goal of this event?|Improve und upgrade the state of DCM FOSS and establish a group of at least three people that are willing to maintain the DCM FOSS application in the medium- to long-term.|
|Who is the target audience of the DCM FOSS application?|Small and medium enterprises. The aim is to allow companies with a single IT-guy to participate easily within the Catena-X DCM usecase, without having to pay a big software vendor.|
|What should I bring to the event?|Bring your DEV machine, admin rights to that machine, a working GitHub account and that sweet delicious brain of yours. |
|Where can I find the Catena-X standards?| You can find released versions in the [standard library](https://catena-x.net/de/standard-library)|
|When preparing for the challenge, what should I focus on?|Familiarize yourself with [the current state of the application](https://github.com/eclipse-tractusx/demand-capacity-mgmt) and [CX-0128 in Version 2.0.0](https://catena-x.net/de/standard-library) |
|The standard library does not contain version 2.0.0, only version 1.0.0| Depending on when you read this, CX-0128 might not have been publicly released yet. |
|How am I supposed to work on something without the most recent version of the corresponding standard?| Guides with access to all (even not yet released) standards will be present during the event.|




### Details Challenge 1: 


### Details Challenge 2: 

```mermaid
%%{
  init: {
    'flowchart': { 'curve': 'stepBefore' },
    'theme': 'base',
    'themeVariables': {
      'primaryColor': '#00A5E1',
      'primaryTextColor': '#fff',
      'primaryBorderColor': '#8A9DB3',
      'lineColor': '#374656',
      'secondaryColor': '#D7E9F4',
      'tertiaryColor': '#F0F8FF'
    }
  }
}%%
flowchart LR
    subgraph "Wayne Enterprises"
       TWIN_A((   Vehicle   )) --> SLBAB(SingleLevelBOMAsBuilt) 
    end
    subgraph "Umbrella Corporation"
        SLBAB--> TWIN_B((Transmission))
        TWIN_B--> SLBAB2(SingleLevelBOMAsBuilt) 
    end
     subgraph "Stark Industries"
        SLBAB2--> TWIN_C((GearBox Shaft))
    end

```

### Details Challenge 3: 

```mermaid
%%{
  init: {
    'flowchart': { 'curve': 'stepBefore' },
    'theme': 'base',
    'themeVariables': {
      'primaryColor': '#00A5E1',
      'primaryTextColor': '#fff',
      'primaryBorderColor': '#8A9DB3',
      'lineColor': '#374656',
      'secondaryColor': '#D7E9F4',
      'tertiaryColor': '#F0F8FF'
    }
  }
}%%
flowchart LR
    subgraph "Wayne Enterprises"
      direction TB
      TWIN_A((   Vehicle   )) --> SLBAB(SingleLevelBOMAsBuilt)  
      TWIN_A -.-> SerialPart(SerialPart)
    end
    subgraph "Umbrella Corporation"
        direction TB
        SLBAB(SingleLevelBOMAsBuilt)  --> TWIN_B((Transmission))
        TWIN_B --> SLBAB2(SingleLevelBOMAsBuilt)  
        TWIN_B -.-> Batch(Batch)
    end
     subgraph "Stark Industries"
        direction TB 
        SLBAB2--> TWIN_C((GearBox Shaft))
        TWIN_C -.-> JIS(JustInSequence)
    end
```



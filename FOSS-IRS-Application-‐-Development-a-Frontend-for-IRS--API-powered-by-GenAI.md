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
- Ensure that you have access to your github account
- Install [Insomnia REST](https://insomnia.rest/download) on your local machine
- Familiarize yourself with the IRS OpenAPI
- Choose your favorite LLM and the GenAI client to be used (GPT-4o,LLaMA, RoBERTa), (ChatGPT,Tabnine)

## Questions and Answers



### Details Challenge 1: 


### Details Challenge 2: 

```mermaid
%%{ init: { 'flowchart': { 'curve': 'stepBefore' } } }%%
flowchart LR
    subgraph Company_A
       TWIN_A((   Vehicle   )) --> SLBAB(SingleLevelBOMAsBuilt) 
    end
    subgraph Company_B
        SLBAB--> TWIN_B((Transmission))
    end

```

### Details Challenge 3: 

```mermaid
%%{ init: { 'flowchart': { 'curve': 'stepBefore' } } }%%
flowchart LR
    subgraph Company_A
      direction TB
      TWIN_A((   Vehicle   )) --> SLBAB(SingleLevelBOMAsBuilt)  
      TWIN_A -.-> SerialPart(SerialPart)
    end
    subgraph Company_B
        direction TB
        SLBAB(SingleLevelBOMAsBuilt)  --> TWIN_B((Transmission))
        TWIN_B -.-> Batch{Batch]
        TWIN_B --> SLBAB2(SingleLevelBOMAsBuilt)  
    end
     subgraph Company_C
        direction TB 
        SLBAB2--> TWIN_C((GearBox))
        TWIN_C -.-> JIS(JustInSequence)
    end
```



## G2P Connect - Integration Specifications

### 1. Introduction

G2P Connect Integration Specifications open source effort goal is to standardise the key integrations across functional categories defined in G2P Connect Technology Architecture Blueprint. 


### 2. Assumptions

#### 2.1 Specifications Vs Protocols Vs Implementation

G2P Connect Integration Specification assumes interaction between DPG projects, Proprietary / Existing systems may vary due to underlying landscape across countries. For e.g., <br>

1. Few countries may have centralised payment switch operated by central bank while others may operate directly with financial institutions
2. Countries may decide to manage ID to Financial Address mapping either at Payment Switch layer or Financial Institution(s) or Beneficiary Management Platforms or an independent entity, etc

For these reasons, operational protocols to call the interfaces and implementation specifics are out side the scope.

### 3. Technical Design Considerations

#### 3.1. Transport layer agnostic
1. G2P Connect Integration Specification focus primarily on standardising the interfaces for input and output formats that are transport layer agnostic viz. JSON entities over HTTPS, Event based messaging and File transfers using HTTPs or secure FTP. 
2. Separation of transport layer messaging and functional layer processing. Most of the entities shall have header to uniquely identity each message relay on transport layer. 
3. Standard HTTP error codes are used across all transport layers.
4. Functional errors are 

#### 3.2 File based processing 
3. For file based exchange it is recommended to use the JSON payloads. JSON format is hierarchal, self describing to help in integrations. 
4. If a country has use cases to use other file payload formats like CSV then it is recommended to use the same JSON definitions by flattening each record as row. In these scenarios, JSON header should be assumed to be part of the first row in CSV file.


### 2. Functional Areas

Below interface codes help to easily identity functional areas for implementation partners to 

| Interface Code | Description | 
| -------------  | ----------- |
| AUTHZ | Auth & Authz | Guidelines on Authentication & Authorisation | 
| DISBMT | Disburse | APIs to initiate disbursement, check disbursement status, etc., |
| FAMAP | Financial Address Mapper | APIs to link, unlink, resolve, check status, etc., of ID to Financial Address (FA) mapping | 
| ID | IDentity | APIs to foundational identity authentication & eKYC services | 
| SM | Scheme Management | APIs to manage G2P schemes - define, eligibility rules, disbursement rules, sponsor accounts linking, etc., | 
| BM | Beneficiary Management | APIs to manage Beneficiaries for G2P payments - enrol, check eligibility, digital credentialing, etc., |
| DC | Digital Credentialing | APIs to issue, manage digital verifiable credentials to eligible beneficiaries | 
| PS | Payment Switch  | APIs to integrate with PS


# OJP Release Management and Request Workflows

## 1. Purpose and scope 

This document explains how OJP-Users can report an incident, ask a question, or request a new feature for OJP. It also describes how releases move through the development and operating environments. 

The three request workflows use the same basic structure: the OJP-User submits a GitHub issue using the relevant template; SKI+ reviews and coordinates the request; and the OJP-User receives an answer, including links to any follow-up work. The workflows differ mainly in what is being assessed and who needs to investigate it.  

**GitHub boards and tracking:** The existing GitHub issue board, feature timeline, and release notes remain in use. OJP-Users can follow the status of issues and, where applicable, the progress of planned work through GitHub.  

We use following roles:  
- OJP-User has API keys and requests the service to provide specific information for systems or travellers. 
- OJP-Provider is running the service and maintains it by providing it as defined in QoS 
- SKI+ owns the service on behalf of the FoT and cares about development, data integration and interoperability with international services. 

## 2. Incident workflow

### What is an incident ?

An OJP-User should report an incident when OJP behaves in a way they believe is incorrect or unexpected. The OJP-User may not have enough information about OJP’s requirements or the data used to process a request to decide whether the behavior is actually a defect. The OJP provider and SKI+ therefore assess the behavior.

### Workflow 

1. **The OJP-User submits an incident.** The OJP-User opens a GitHub issue using the incident template and describes the behavior they observed. 

2. **The OJP provider investigates.** The provider checks whether OJP behaved as designed. 

3. **The review leads to one of three outcomes:**

    - **Bug:** If OJP did not behave as designed, a bug ticket is created. The development team adds the work to its backlog and plans a fix according to priority. 
    
    - **Possible feature request:** If OJP behaved as designed but doesn’t meet the OJP-User’s need, SKI+ can assess whether the need should be addressed in the future. If appropriate, a feature request is started. 
    
    - **Expected behavior:** If OJP behaved as intended, the behavior is explained to the OJP-User. The explanation may note relevant limitations, such as missing data. 

4. **SKI+ responds to the reporter.** The response explains the outcome and any next steps. If a bug or feature ticket was created, its GitHub link is included so the OJP-User can follow its status.

![](./docs/img/flow-1-incident-request.png)

_Figure 1 Incident workflow: investigate whether the behavior is a bug, an expected behavior, or a potential feature need._

## 3. Question workflow

### What is a question ? 

OJP-Users can submit questions about OJP 2.0 or related applications. SKI+ aims to answer straightforward questions directly. If the question is complex or lacks necessary context, SKI+ asks the OJP provider for help.  

### Workflow

1. **The OJP-User submits a question** using the Question template in GitHub. 

2. **SKI+ reviews the question.**

    - If the answer is clear, SKI+ prepares and sends a response. 
    - If more expertise or context is required, SKI+ assigns the question to the OJP provider. 

3. **The OJP provider analyses the question** and advises how it should be answered. The provider may identify the need for further action, such as a bug ticket or feature request. 

4. **SKI+ sends the response** to the OJP-User, including any explanation of follow-up work and relevant links. Ongoing work is created by SKI+ or the OJP provider, not by the OJP-User.  

![](./docs/img/flow-2-question.png)

_Figure 2 Question workflow: SKI+ answers directly where possible and consults the OJP provider when needed._

## 4. Feature request workflow 

### What is a feature request ? 

A OJP-User should submit a feature request when they would like OJP to provide a capability that is not currently available. A request is an input for evaluation; it does not automatically mean the feature will be developed. SKI+ decides whether the request should proceed.

### Workflow

1. **The OJP-User submits a feature request** using the Feature Request template in GitHub. 

2. **SKI+ evaluates the request** and decides whether it should be considered for implementation. 

    - If it will not proceed, SKI+ explains the decision to the OJP-User. 
    - If it is accepted for further analysis, SKI+ involves the OJP provider. 

3. **The OJP provider prepares a general description** of the requested feature. 

4. **The feature is added to the backlog** and handed to development for planning and implementation in line with the agile process. 

5. **SKI+ informs the OJP-User** of the decision and any next steps, providing links to the GitHub description or ticket. The OJP-User can follow progress on GitHub.  

![](./docs/img/flow-3-feature-request.png)

_Figure 3 Feature request workflow: SKI+ evaluates the request, the provider documents accepted work, and development plans it through the backlog._

## 5. How the workflows relate

All three workflows begin with a OJP-User-submitted GitHub issue and end with a response from SKI+. The main distinction is the question being answered:

| **Workflow** | **Main question** | **Typical outcome** |
| - | - | - |
| **Incident** | Did OJP behave as designed? | Explanation, bug ticket, or possible feature request |
| **Question** | What information or explanation does the OJP-User need? | Answer, sometimes supported by the provider or linked follow-up work |
| **Feature request** | Should OJP add the requested capability? | Decision and, if accepted, a description and backlog item |

An incident can lead to a bug ticket or reveal a need for a feature request. A question can also lead to a bug ticket or feature request if the investigation identifies a change that is required. 

## 6. Release process

### Environments

The release process uses separate environments to distinguish active development, OJP-User testing, pre-production validation, and the live service: 

- **DEV:** The latest development builds. Changes may be unstable, for internal use only. 

- **TEST:** Stable versions made available for early OJP-User testing. 

- **INT:** A stable release candidate is tested before the production release. 

- **PROD:** The live production environment.  

![](./docs/img/release-pipeline.png)

_Figure 4 Release pipeline: changes progress from DEV through TEST and INT before being released to PROD._

### Release candidate and OJP-User feedback 

The release candidate is placed in INT before the planned production rollout so that OJP-Users can test it and report incidents. Feedback for different stages like TEST and INT are made in the same way as for PROD as incident, question or feature request by filing in the mandatory filed with the stage in use. 

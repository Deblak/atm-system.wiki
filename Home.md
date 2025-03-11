# Welcome to the atm-system wiki!

Basic ATM system with **Java** (JDK 17). No external libraries. No frameworks. 

This ATM system have 3 use cases : validate pin, withdraw ans request balance. 

## 1- Uses cases
### A - Validate PIN

|Validate PIN |         |
|-------------|---------|
|Primary actor|Customer |
|Description |Help to unlock card: the customer wants to activate his card with the ATM.|
|Precondition |(PIN) Card not validated|

|Steps       |#|Basic Scenario  |Alt|Extensions   |
|------------|-|----------------|---|-------------|
|Start       | |                |   |             |
|            |1|Enter PIN code  |A.1|Not valid (retry)|
|End         | |                |   |             |


### B - Withdraw

|Withdraw     |           |
|-------------|-----------|
|Primary actor|Customer   |
|Secondary actor|Bank     |
|Description  |Help to choose amount|
|Precondition | - Authenticated <br> - Available: at least some cash|

|Steps       |#|Basic Scenario  |Alt|Extensions  |
|------------|-|----------------|---|------------|
|Start       | |                |   |            |
|            |1|Choose withdraw |A.1|! Enough local cash !|
|            |2|Enter amount    |A.2|! Enough account balance !|
|            |3|Validate        |A.3|! Valid amount (42) !|
|            |4|Take money      |A.4|! Cash jam !|
|            | |                |A.5|! Bank not available !|
|End         | |                |   |            |

### C - Request balance

|Request balance|           |
|---------------|-----------|
|Primary actor  |Customer   |
|Secondary actor|Bank       |
|Description |Help customer to know how much money|
|Precondition |Authenticated|

|Steps       |#|Basic Scenario  |Alt|Extensions    |
|------------|-|----------------|---|--------------|
|Start       | |                |   |              |
|            |1|Choose balance  |A.1|! Bank not available !|
|            |2|(Read balance)  |   |              |
|End         | |                |   |              |



## 2- CRC cards

|AtmHardware                      |     |
|---------------------------------|-----|
|ATM hardware management for cash |     |
|**Behavior** <br> - Check available cash <br> - Verify jam cash|**Communication** <br> - Card <br> - Operation 
---
|Card                           |     |
|-------------------------------|-----|
|Unlock and access bank account |     |
|**Behavior** <br> - Validate PIN <br> - Unlock card|**Communication** <br> --- <br> --- |
---
|Operation       |     |
|----------------|-----|
|Bank operations |     |
|**Behavior** <br> - Request withdraw <br> - Request balance|**Communication** <br> - AccountInfo <br> - HardwareService |
---
|Account        |     |
|---------------|-----|
|Account in bank|     |
|**Behavior** <br> - Verify balance |**Communication** <br> - Operation |

## 3- UML diagram

![image](https://github.com/user-attachments/assets/a5d10237-1cc2-4f98-bf0d-3339dfb6536c)
>Note: This UML diagram is created with [VisualParadigm](https://online.visual-paradigm.com)

### 4- Flow packages

```mermaid
---
title: co.simplon.atmsystem
---
flowchart LR
    Application -.-> AtmController;
    AtmController -.-> AtmManager;
    AtmManager -.-> services;
    services -.-> utils;
    services -.-> entities;
```
>Note: This visual is created with [Mermaid](https://mermaid.js.org/)

Description:
* Application: run the application (main)
* AtmController (controllers): run interaction with the user (like a prompt manager)  -> used by Application
* AtmManager (managers): manage services (called based on the user's choices in the menu)  -> used by AtmController
* services: logic for each behaviors  -> used by AtmManager
* entities: domain objects -> used by services
* Utils: generic utility (and helpers), used for common tasks  -> used by services
* UserInputs (utils): manage user input with Scanner, collect information for ATM actions  -> used by services




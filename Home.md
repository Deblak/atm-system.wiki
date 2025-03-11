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

|HardwareService                           |     |
|------------------------------------------|-----|
|ATM hardware services management for cash |     |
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
|Account Bank responses |     |
|**Behavior** <br> - Verify balance |**Communication** <br> - Operation |

## 3- UML diagram

![image](https://github.com/user-attachments/assets/259fbddc-8e01-492e-91fd-dca4d9ff8593)
>Note: This UML diagram is created with [VisualParadigm](https://online.visual-paradigm.com)

>Note: This UML diagram is created with [Mermaid](https://mermaidjs.github.io/)

```mermaid
---
title: co.simplon.atmsystem.entities
---
classDiagram
    note "Getters and Setters are ominitted"

    class Card {
        -cardNumber: int
        -pin: int
        -unlockStatus: boolean
        +Card()
        +toString()
    }

    class Operation {
        -amount: double
        +Operation()
    }

    class Account {
        -cardNumber: int
        -balance: double
        +Account()
        +toString()
    }

    class HardwareService {
        -availableCash: int
        +HardwareService()
        +toString()
    }

    Card 
    HardwareService "1" o-- "0..*" Operation : Operation operation
    Account "1" o-- "0..*" Operation : Operation operation
```
#### Flow responsibilities
```mermaid
---
title: co.simplon.atmsystem
---
flowchart LR
    Application -.-> AtmController;
    AtmController -.-> AtmManager;
    AtmManager -.-> package.services;
    package.services -.-> package.utils;
```



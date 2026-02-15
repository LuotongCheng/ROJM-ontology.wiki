# Work Adjustment Module

The **Work Adjustment Module** models the dynamic process through which mismatches between a **Worker** and a **Work Environment Actor** are addressed.

**Work Adjustment** is modeled as an **event** triggered by an **Expectation Unfulfillment** situation. Through this event, changes are made to aspects of the worker or the work environment in order to bring about an **Expectation Fulfillment** situation. This module captures how fit is created, restored, or maintained over time.

![work adjustment](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/work%20adjustment.png)

## Core Entities 

### Expectation Unfulfillment
- Modeled as a **situation**
- A mismatching situation (complementary fit) in which an **Unfulfilled Expectation** stands in
- `Triggers` a **Work Adjustment** event

### Expectation Fulfillment
- Modeled as a **situation**
- A matching situation in which a **Fulfilled Expectation** stands in
- `Brought about` by **Work Adjustment** event

### Work Adjustment
- Modeled as an **event**
- `Triggered` by one or more **Unfulfilled Expectations**
- `Brings about` an **Expectation Fulfillment** situation
- **Adjustment Actors** `participate in` this event

### Adjustment Actors
- Modeled as a **role mixin**
- Played by Worker and/or Work Environment Actor
- `Participates in` initiating or implementing the **Work Adjustment**

### Adjustment Resource
- Modeled as a **role mixin**
- May be played by any suitable entity (e.g., technology, tools, human support)
- `Participates in` the **Work Adjustment** process

### Cost
- Modeled as a **quality**
- `Inheres in` a **Work Adjustment**
- Represents financial expenditure

### Types of Work Adjustment

**Work Adjustments** are classified based on the type of change they bring about.

#### 1. Addition
- Modeled as an **event**
- `Creates` a new entity (**Added Entity**)
- The added entity becomes a **Satisfier** in fulfilled expectation situation

Examples:
- Worker acquires a new skill (new Worker Aspect)
- Organization introduces new equipment
- Hiring a coach

#### 2. Modification
- Modeled as an **event**
- Alters an existing entity (**Modified Entity**) so that it becomes a **Satisfier**
- The entity persists but changes state

A Modification:
- `Terminates` the **Pre-Modified State**
- `Creates` the **Post-Modified State**

Examples:
- Improvement of a worker’s skill level
- Adjustment of a work schedule
- Modification of a task

#### 3. Removal
- Modeled as an **event**
- `Terminates` an existing entity (**Removed Entity**)
- The removed entity `stands in` the unfulfillment situation

Examples:
- Eliminating a task
- Removing equipment

### Satisfier
- An entity whose existence determines whether an expectation is satisfied
- May be **Added entity** or **Post-Modified State**
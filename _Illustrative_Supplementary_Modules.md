In addition to the three core modules, we provide several supplementary or sub-modules to illustrate how the core concepts can be extended and specialized. These sub-modules are not exhaustive but serve as illustrative extensions that demonstrate the extensibility of the core modules. Future researcher can adapt or extend it to suit their specific domains and business contexts.

## Agent Classification 
![alt](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/agent%20classification%20.png)

In this ontology, **Agents** are understood as human or social agents (i.e., software agents are out of scope). Agents are entities with intentionality and can bear Intentional Aspects. 

Agents are classified into **Person** (human agent) and **Collective Agent** (social agent composed of multiple persons). Persons may play multiple roles in the work context, including **Worker**, **Supervisor, Colleague, Team Member**, and **Individual Employer**. Roles are anti-rigid and context-dependent, enabling the same person may act as different work-related positions in different situations. Person is characterized by demographical attributes like age, gender, and education level. Collective Agents includes **Team, Organization**, and **Collective Employer**. Both Team and Organization are characterized by a size attribute. Organization may play a Collective Employer role. 

## Agent Aspect
![alt](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/agent%20aspect.png)

**Intentional Aspect** is a category that groups aspects expressing an agent’s intentional orientation toward states of affairs. Intentional Aspects may inhere in all types of **Agents**. Examples include **Value, Expectation** (demand, need), **Personal Interest Profile, Preference, Value System**. 

A **Value System** is modelled as a complex intentional mode, composed of multiple **Values** and **Preferences**. A **Interest Profile** is also modelled as a complex intentional mode inhering in a Person and composed of multiple **Vocational Interests**. To capture relative salience among interests, the profile also includes **Preferences** that order or weight these interests. 

A **Preference** is an Intentional Aspect that establishes a comparative ordering between entities of the same kind, such as **Values** or **Interests**. Values and Interests can be instantiated from Value Type and Vocational Interest Type. 

An **Expectation** is modelled as an Extrinsic Mode inhering in an **Agent**, but are externally dependent on a Satisfier (i.e., an external entity whose existence determines whether the expectation is fulfilled). 

**Work Style** is an Intrinsic Mode that may inhere in any agent, individual or collective. It captures characteristic patterns in how work is performed. 

**Work Culture** is an Intrinsic Mode that inheres only in Collective Agents. It includes specializations such as Team Culture and Organizational Culture.

Certain aspects are specific to Persons and do not inhere in Collective Agents in this ontology. **Capability** is modelled as a category of Intrinsic Modes whose instances can be **Skill, Knowledge,** and **Innate Ability**. These aspects inhere in a particular Person. Each may be instantiated from a corresponding type: **Skill Type, Knowledge Type**, and **Ability Type**. Capabilities may be further characterized by a **Proficiency Level**, modelled as a quality inhering in the Capability.

A **Health Condition** is an Intrinsic Mode inhering in a Person and instantiated from a Functional Variation Type. Health conditions are further characterized by a Severity Level, modelled as a quality inhering in the Health Condition.

**Personality Trait** and **Professional Virtue** are enduring personal characteristics relevant to work behaviour, modelled as Intrinsic Modes inhering in a Person and instantiated from a Personality Type and Virtue Type.

## Employment Aspect
![alt](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/employment%20aspect.png)

**Employment** is modelled as a **relator** that `mediates` between a **Worker** and an **Employer** and links the **Job Role** played by a **Person** within a specific workplace context. A particular Employment is instantiated from an **Employment Type** (e.g., full-time, part-time).

Employment bears several intrinsic aspects. **Work Arrangement Aspect** is a category of aspects, which captures how work is organized and carried out. It includes **Work Location** (intrinsic mode) that specifies where work takes place (e.g., on-site, remote, or hybrid), **Work Schedule** (intrinsic mode) that describes the days and times of the week that a Worker is expected to be at work, **Workload** (quality) that specifies the amount of time worked. 

Employment also includes a **Mobility Condition** as an intrinsic aspect. This includes **Commute Distance** (quality) that represents the physical distance between the worker’s residence and the workplace, and **Business Travel Frequency** (quality) that indicates how often work-related travel is required as part of the Employment. **Compensation** is also an intrinsic aspect of an Employment. It is characterized by Salary and Benefit (e.g., bonuses, travel-related benefits). 

This module also includes an explicit modelling of work experience, which is not represented in the Agent Aspect sub-module. Work experience is not treated as an attribute of a person. Instead, it is understood as the result of a person’s participation in past employment relationships. To capture this, work experience is modelled through a **Former Employment** relator. A single person may participate in multiple instances of former employment. Each Former Employment relator mediates the Person, and a Former Job Role, which is modelled as a **historical role** representing a job role played by the Person in the past. In addition, Former Employment includes a duration attribute, which captures the temporal extent of each past employment relationship. This allows the model to represent how long each role was held by the Person.

## Interpersonal Relationship
![alt](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/interpersonal%20relationship.png)

Interpersonal Relationships in a workplace context is a social relationships that emerge from collective Work Activities. An **Interpersonal Relationship** is modelled as a relator that involves at least two **Persons**, each of whom plays a **Relationship Roles** within the relationship. Relationship Roles include roles such as **Worker, Supervisor, Colleague**, and **Team Member**. A Person may play different Relationship Roles in different Interpersonal Relationships, and an Interpersonal Relationship may involve participants playing the same or different Relationship Roles. The relator makes the Interpersonal Relationship between the involved Persons true by depending on the relational aspects of its relata, such as their responsibilities and engagement in shared work contexts.

Interpersonal Relationships in the workplace form and evolve through a series of **Collective Work Activities**, understood as a relationship history ([Mika & Gangemi, 2016](https://www.w3.org/2001/sw/Europe/events/foaf-galway/papers/fp/descriptions_of_social_relations/)). For example, a supervisory relationship between a Supervisor and a Worker emerges through Supervision activities, while relationships among Team Members evolve through Teamwork activities. 

As a type of social relationship, an Interpersonal Relationship is characterized by several dimensions that describe how the relationship is experienced. A key characteristic is **Work Relationship Valence** (intrinsic mode), which captures the overall affective orientation of the relationship (e.g., supportive, neutral, or conflictual). Another important aspect is **Work Tie Strength**, which represents the intensity and robustness of the relationship and is composed of multiple characteristics of social interaction, such as **Interaction Frequency** (including Feedback Frequency), and **Intervention Degree**. Other aspects of an Interactional Relationship include Interaction Mode (e.g., face-to-face, digital) and **Communication Clarity**, such as the **Instruction Clarity**. 

## Workplace Supplies
![alt](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/workplace%20supplies.png)

This sub-module represents work-related support and resources that are understood as supplies provided by an Employer to a Worker. The **Provision** relationship is reified as a relator grounded in relational normative qualities (e.g., duty to provide and right to receive) that inhere in the involved Agents. The Provision relator involves a **Supplier**, a **Receiver**, and **Supplied Entities**. Supplier and Receiver are modelled as roles played by Agents. A typical Supplier is an Employer, while a typical Receiver is a Worker. 

The **Supplied Entity** is also modelled as a role, which may be played by entities of different ontological natures. The model distinguishes two general types of supplies based on their ontological relation to events: **Event-ungrounded Supplies** and **Event-grounded Supplies**. Event-ungrounded Supplies are entities whose existence and availability do not presuppose execution by events. Typical examples include **Physical Resources** (e.g., Work Equipment and Work Facilities) and **Informational Resources** (e.g., Manuals and Documents). These entities are Non-agentive Physical Object or Non-agentive Social Object that may be used or during Work Activities, but their existence is not dependent on any event. 

Event-grounded Supplies, by contrast, are entities whose fulfilment or realization necessarily involves events. Examples include **Training, Services**, and **Assistance Support**. These supplies are not themselves modelled as events. Instead, they are modelled as Non-Agentive Social Objects that exist before execution or exist without ever being realized in events. Their realization occurs through events such as Training sessions or consulting activities, which are specific types of Work Activities. 

Physical artifacts and places are modelled independently of their work-related use. **Non-agentive Physical Objects** include entities such as rooms, buildings, and artifacts. Their contextual use within work-related provisions is captured via roles, such as Work Equipment or Work Facility. These roles are anti-rigid and externally dependent on social contexts. **Physical Workplace Conditions** (e.g., light level, noise, and temperature) are modelled as an Intrinsic Mode inhering in Non-Agentive Physical Objects. **Accessibility Level** is modelled as an aspect that may inhere in either a Non-agentive Physical Object or Non-agentive Social Object. 

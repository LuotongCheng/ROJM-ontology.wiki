This module models complementary fit as a relationship between a **Worker** and a **Work Environment Actor** (see [Agent Classification](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/agent%20classification%20.png)).

**Complementary fit** occurs when one party provides what the other **expects**. In this ontology:

- The work environment satisfies the worker’s **needs**, or
- The worker satisfies the work environment actor’s **demands**.

**Complementary fit** is specialized into:

- **Needs–Supplies Fit**
- **Abilities–Demands Fit**

Give the person-environment (P-E) fit theory (Kristof-Brown & Guay, 2011; Muchinsky & Monahan, 1987), the ontological nature of complementary fit is the **satisfaction of expectations**.

![complementary fit](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/complementary%20fit.png)

## Core Entities

### Worker
- Modeled as a **role** played by a **Person**.
- `Involved` in **complementary fit** relations.
- May have needs or be subject to demands.

### Work Environment Actor
- Modeled as a **role mixin**.
- `Involved` in **complementary fit** relations.
- Can be instantiated by:
  - A **Collective Agent** (e.g., organization, team)
  - A **Person** (e.g., supervisor, colleague, team member)
  - May also be an **Employer**, instantiated by either a collective entity or a person.

This design reflects the multi-level nature of the work environment in P–E fit theory.

### Complementary Fit

- Modeled as a **relator**.
- `Mediates` between one **Worker** and one **Work Environment Actor**.
- Serves as the **truthmaker** for the claim that complementary fit holds.
- Grounded in one **Fulfilled Expectation** of either party.

**Complementary fit** is classified as an **external descriptive relationship**, since it depends on descriptive aspects (Expectations) that `inhere in` its relata and `depend on` external entities (Guarino et al., 2018).

### Expectation

An **Expectation** represents an agent’s normative or anticipatory stance toward a state of affairs.

- Modeled as an **Extrinsic Mode**
- `Inheres in` an **Agent**
- Has **propositional content** referring to a state of affairs (situation)
- Is `externally dependent on` a **Satisfier**

Expectations may represent: Needs, demands, or other normative or anticipatory intentional state

### Expectation Content
- Abstract propositional content describing what is expected.
- May or may not `be satisfied` in reality.

### Expectation Strength
- A **quality** inhering in an **Expectation**.
- Indicates normative or anticipatory force (e.g., necessary, mandatory, optional).

### Satisfier
- A **role mixin** played by an **Entity**.
- Referred in the propositional content.
- `Stands in` an `expectation fulfillment` situation 

### Entity
- Modeled as a **mixin**.
- May be rigid (e.g., objects, aspects) or anti-rigid (e.g., roles, phases).

## Fulfillment and Phases

Expectation satisfaction is represented through **situations** and **phases**.

### Fulfillment Situation
A situation in which the **propositional content** of an **Expectation** `is satisfied`.

### Fulfilled Expectation
- A **phase** of an **Expectation** in which satisfaction holds.
- Grounds a **Complementary Fit** relator.

### Unfulfilled Expectation
- A **phase** in which satisfaction does not obtain.
- Characterized by an **Unfulfillment Degree**.

### Unfulfillment Degree
- A **quality** `inhering in` an **Unfulfilled Expectation**.
- Captures the extent of deviation from satisfaction conditions.

## References 
Guarino N, Sales TP, Guizzardi G. Reification and truthmaking patterns. In: Trujillo JC, Davis KC, Du X, Li Z, Ling TW, Li G, Lee ML, editors. Conceptual modeling. Lecture Notes in Computer Science. Vol 11157. Cham (CH): Springer; 2018. p. 151-165. doi:10.1007/978-3-030-00847-5_13

Kristof-Brown A, Guay RP. Person–environment fit. In: Zedeck S, editor. APA handbook of industrial and organizational psychology. Vol 3: Maintaining, expanding, and contracting the organization. Washington (DC): American Psychological Association; 2011. p. 3-50. doi:10.1037/12171-001

Muchinsky PM, Monahan CJ. What is person-environment congruence? Supplementary versus complementary models of fit. J Vocat Behav. 1987;31(3):268-277. doi:10.1016/0001-8791(87)90043-1 
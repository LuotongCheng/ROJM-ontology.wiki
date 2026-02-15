# Supplementary Fit Module

This module models supplementary fit as a **comparative relationship** between a Worker and a Work Environment Actor (see [Agent Classification](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/agent%20classification%20.png)).

In contrast to complementary fit (which is grounded in expectation satisfaction), supplementary fit holds when the Worker and the Work Environment Actor are **similar with respect to relevant aspects**, such as: **Values**, **Interests**, and **Personality Traits**. 

Supplementary fit is reified as a **relator**, serving as the truthmaker for the claim that supplementary fit holds. It is grounded in the existence of exactly one **Worker Aspect** and exactly one corresponding **Workplace Aspect**, defined along a given **Supplementary Fit Dimension**.

To make the comparative nature explicit, the similarity between these two aspects is reified as a separate relator called the **Similarity Relationship**. This relator `involves` the **Worker Aspect** and the **Workplace Aspect**. The Similarity Relationship is grounded in the **Comparable Qualities** that inhere in each aspect. Supplementary fit holds in virtue of these comparable qualities being sufficiently close (i.e., similar) in the relevant conceptual space.

The **Supplementary Fit** relator, therefore, is grounded in the existence of:
- the Worker Aspect,
- the corresponding Workplace Aspect, and
- their Similarity Relationship.

Because the grounding elements (Comparable Quality) are intrinsic aspects inhering in the relata (Worker Aspect and Workplace Aspect), supplementary fit is classified as an **internal descriptive relationship** (Guarino et al., 2018).

![supplementary fit](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML_diagram/supplementary%20fit.png)

## Core Entities

### Worker
- Modeled as a **role** played by a Person.
- `Involved` in **supplementary fit** relations.

### Work Environment Actor
- Modeled as a **role mixin**.
- May be instantiated by collective agents or persons.

### Supplementary Fit
- Modeled as a **relator**
- `Involves` one **Worker** and one **Work Environment Actor**
- Grounded in the existence of:
  - One Worker Aspect
  - One Workplace Aspect
- These aspects must belong to the same **Supplementary Fit Dimension**

Supplementary fit holds when the two aspects are sufficiently similar.

### Supplementary Fit Dimension

A **category** representing the dimension along which comparison occurs.

Examples: Values systems (value profiles), interests profiles, personality profiles

### Worker Aspect and Workplace Aspect
- Modeled as **roles**
- Played by instances of a **Supplementary Fit Dimension**
- Ensure that comparison always involves:
  - One worker aspect
  - One workplace aspect
- Prevent comparisons between two worker aspects or two workplace aspects

Supplementary fit is grounded in the mereological sum of these two aspects.

### Similarity Relationship
Similarity is explicitly reified as a **Similarity Relationship** (a relator). `Involves`: 
- One Worker Aspect 
- One Workplace Aspect
- Grounded in their **Comparable Qualities**

Supplementary fit holds in virtue of this similarity.

### Comparable Quality
- Modeled as an **intrinsic aspect**
- Inheres in a **Worker Aspect** or **Workplace Aspect**
- Provides a measurable basis for comparison

Examples: Value priorities, trait levels, interest intensities

Each Comparable Quality has a **quale**, representing its value.

### Quale and Conceptual Space
- A **quale** represents the value of a **Comparable Quality**.
- May be modeled as a position or region in a conceptual space.
- Similarity holds in virtue of the closeness of qualia in that space.

## References
Guarino N, Sales TP, Guizzardi G. Reification and truthmaking patterns. In: Trujillo JC, Davis KC, Du X, Li Z, Ling TW, Li G, Lee ML, editors. Conceptual modeling. Lecture Notes in Computer Science. Vol 11157. Cham (CH): Springer; 2018. p. 151-165. doi:10.1007/978-3-030-00847-5_13
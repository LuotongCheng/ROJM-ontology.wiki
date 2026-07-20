![supplementary_fit_module](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML%20diagrams/supplementary_fit_module.png)

**Supplementary Fit**: A comparative relation between a worker and a work-environment actor concerning the similarity of their characteristics along a specified dimension, such as values, personality, or interests. Supplementary Fit is modelled as a «relator» to reify each fit comparison as a first-class entity with its own properties. The relator provides an explanation of the supplementary-fit relation by identifying the two actors, the corresponding modes being compared, and the S-F Mode Proximity that quantifies their similarity. It thereby makes explicit whose characteristics are compared, along which dimension, and to what extent they are similar. It serves as the truthmaker for the claim that a particular worker stands in a supplementary-fit relation with a particular work-environment actor.

**Supplementary Fit Actor**: An agent that participates in a particular supplementary-fit relation, as either the focal worker or the work-environment counterpart. Supplementary Fit Actor is modelled as a «roleMixin» because the role may be assumed by agents of different kinds, including persons, teams, and organizations.

**S-F Worker**: A worker considered as the focal person in a supplementary-fit relation. S-F Worker is modelled as a «role» because it is a contingent specialization of Worker.

**S-F Environment Actor**: A work-environment actor that serves as the environmental counterpart of a worker in a particular supplementary-fit situation. It is modelled as a «roleMixin» because the role can be assumed by agents of different kinds, such as a person, team, or organization.

**Supplementary Fit Mode**: A mode inhering in an agent that represents a structured configuration of characteristics used in a supplementary-fit comparison. A Supplementary Fit Mode does not represent only one isolated characteristic. It represents a configuration of related characteristics, together with their relative priorities or intensities. Examples include a value system composed of multiple values, a personality profile composed of multiple traits, and an interest profile composed of multiple interests. Supplementary Fit Mode is modelled as a «category» because it can be different categories of complex modes that can be used as dimensions of supplementary-fit assessment.

**S-F Mode Type**: A higher-order type that identifies the kind of characteristic configuration used in a supplementary-fit comparison. S-F Mode Type is modelled as a «type» because its instances are themselves types of Supplementary Fit Mode, rather than individual modes. Its instances include Value System, Personality Profile, and Interest Profile. The specialization set is incomplete because other types may also be relevant to supplementary fit. 

**Value System**: A structured configuration of values borne by an agent, including the relative priority or importance assigned to each value. For example, a worker’s value system may include achievement, autonomy, and flexibility, with each value having a different priority.

**Personality Profile**: A structured configuration of personality traits borne by an agent, including the relative level or strength of each trait. For example, a personality profile may represent an agent’s levels of openness, conscientiousness, extraversion, agreeableness, and neuroticism.

**Interest Profile**: A structured configuration of interests borne by an agent, including the relative intensity of each interest. For example, an interest profile may represent the relative strength of realistic, investigative, artistic, social, enterprising, and conventional interests.

**S-F Worker Mode**: A Supplementary Fit Mode inhering in the S-F Worker and used as the worker-side mode in a particular supplementary-fit comparison. S-F Worker Mode is modelled as a «roleMixin» because it is a role that may be assumed by modes of different types, such as a Value System, Personality Profile, or Interest Profile.

**S-F Environment Actor Mode**: A Supplementary Fit Mode inhering in the S-F Environment Actor and used as the environment-side mode in a particular supplementary-fit comparison. S-F Environment Actor Mode is modelled as a «roleMixin» because it is a role that may be assumed by modes of different types, such as a Value System, Personality Profile, or Interest Profile.

**S-F Mode Strength Vector**: A quality inhering in a Supplementary Fit Mode that quantitatively represents the relative strengths, priorities, or intensities of the characteristics composing that mode. Each coordinate of the vector corresponds to one component of the mode. For example, a value-system vector may represent the priorities assigned to achievement, autonomy, and flexibility: [achievement: 0.8, autonomy: 0.6, flexibility: 0.9]. 

**S-F Mode Proximity**: A derived quality of a Supplementary Fit that represents the measurable closeness between the strength vectors of the worker’s mode and the corresponding mode of the work-environment actor. A higher proximity indicates greater similarity between the two modes. Whether the proximity is sufficiently high to count as supplementary fit may depend on a threshold adopted for the assessment in specific context.

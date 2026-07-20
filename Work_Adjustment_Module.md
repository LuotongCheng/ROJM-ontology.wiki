![work_adjustment](https://github.com/LuotongCheng/ROJM-ontology/blob/main/OntoUML%20diagrams/work_adjustment.png)

**Work Adjustment**: An activity initiated by agents to address unfulfilled expectations in a complementary-fit situation by changing relevant aspects of the worker or the work environment. The change may involve adding, removing, or modifying an entity or its aspects. A Work Adjustment may involve the worker, the work-environment actor, and additional participating agents or resources, and may have associated properties such as cost. Work Adjustment is modelled as an «event» because it occurs in time. It manifests the expectation being addressed and the fulfilment capacity satisfying that expectation. A Work Adjustment may fail or may only partially improve the fulfilment of an expectation.

**Addition**: A Work Adjustment that brings a new entity to satisfy an expectation. It is an event whose outcome is the creation of a new Thing. The created entity may be an object or an aspect inhering in an entity. Examples include providing a worker with new equipment or developing a new skill in a worker.

**Removal**: A Work Adjustment that terminates an existing entity to satisfy an expectation. It is an event whose outcome is the termination of a Thing. The removed entity may be an object or an aspect of an entity. Examples include removing an unnecessary task or withdrawing obsolete equipment.

**Modification**: A Work Adjustment that changes an existing entity or its aspects while the entity itself continues to exist. It changes the condition of an existing entity rather than creating or terminating that entity. The affected entity participates in the event, while the changed aspect is manifested in the event. Examples include changing a worker’s schedule, increasing a worker’s skill-proficiency level, or adjusting a task’s requirements.

**Thing**: An endurant that may participate in or be affected by a Work Adjustment, including agents, non-agentive objects, and dependent aspects. Thing is modelled as a «mixin» because it can be entities of different ontological natures without an identity principle and can classify instances belonging to both rigid and anti-rigid types. Thing is aligned with Endurant in UFO, encompassing both objects and aspects.

**Aspect**: A reified characteristic that is existentially dependent on another endurant, called its bearer. An Aspect may be created, terminated, or manifested through a Work Adjustment. Examples include a worker’s skill, a skill-proficiency quality, a responsibility associated with a worker, or a characteristic of a task. Aspect is aligned with Aspect in UFO.

**Fulfilled Expectation**: An expectation that is satisfied to a sufficient degree because the expected state of affairs has been realized fully. Fulfilled Expectation is modelled as a «phaseMixin» because fulfilment is a contingent and temporary condition that may apply to different kinds of expectations. An expectation may become fulfilled without becoming a different expectation. 

**Unfulfilled Expectation**: An expectation that is not satisfied, or is not satisfied to a sufficient degree, because the expected state of affairs has not been realized to an acceptable extent. Unfulfilled Expectation is modelled as a «phaseMixin» because non-fulfilment is a contingent and temporary condition that may apply to different kinds of expectations. The same expectation may move from the unfulfilled phase to the fulfilled phase as a result of changes in the worker or work environment.

**Fulfilment Degree**: A quality of an expectation that indicates how fully the expectation is satisfied by the corresponding fulfilment capacity of the counterpart actor. Fulfilment Degree allows the ontology to represent partial satisfaction rather than treating an expectation as only fulfilled or unfulfilled. A Work Adjustment may change the Fulfilment Degree even when it does not fully satisfy the expectation.

_**Cost**_: A quantitative characteristic of a Work Adjustment representing the resources required in performing the adjustment.


[back](https://github.com/sjdayday/xschema/wiki/Home)

## Implementing x-schemas

An x-schema is implemented as a Petri net.  This means that any x-schema can be built from Petri net primitives, e.g., as implemented in [PIPECore](https://github.com/sarahtattersall/PIPECore/tree/hierarchical-nets).  However, we propose to make the semantics of x-schemas explicit, to support the following use cases.  As an example, we will build an x-schema to model grasping an object. 
* [create an x-schema dynamically](Create x-schema dynamically)
* [expand the ongoing process of an x-schema](Expand ongoing process as an x-schema ), replacing it with the contents of another x-schema
* [expand a single transition](Expand single transition), replacing it with the contents of one or more other x-schemas
* [add optional standard semantics to an x-schema](Add optional standard semantics), e.g., suspend / suspended, cancel / canceled, etc.  
* link two x-schemas through a common state, such that marking the state in one x-schema also marks it in the other schema 

There are other x-schema capabilities defined in the literature; we propose to start with these, and add more capabilities as necessary. 

In addition to expanding the ongoing process, any other single transition can be expanded.  In the case of Grasp, before we are ready to Close_hand, we must pre-shape the hand while approaching the object.  We model this as the Prepare transition, beginning with Pre-shape:

[[images/transition1.png]]

Initially, Pre-shape is just the basic control flow.  As it replaces the Prepare transition, we add a transition to either end of the basic control flow, and connect the arcs from Enabled and to Ready to the corresponding transitions.

[[images/transition2.png]]
 
Next, we repeat the same process for the Approach x-schema.  The default semantics of a single transition is that the x-schema(s) that replace the transition must (all) complete before the transition marks the outbound place, so both the Pre-shape and Approach x-schemas begin from the same transition and end at the same transition.  

[[images/transition3.png]]
 

  

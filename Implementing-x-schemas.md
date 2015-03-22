[back](https://github.com/sjdayday/xschema/wiki/Home)

## Implementing x-schemas

An x-schema is implemented as a Petri net.  This means that any x-schema can be built from Petri net primitives, e.g., as implemented in [PIPECore](https://github.com/sarahtattersall/PIPECore/tree/hierarchical-nets).  However, we propose to make the semantics of x-schemas explicit, to support the following use cases.  As an example, we will build an x-schema to model grasping an object. 
* [create an x-schema dynamically]([[Create x-schema dynamically]])
* expand the ongoing process of an x-schema, replacing it with the contents of another x-schema
* expand a single transition, replacing it with the contents of one or more other x-schemas
* add optional standard semantics to an x-schema, e.g., suspend / suspended, cancel / canceled, etc.  
* link two x-schemas through a common state, such that marking the state in one x-schema also marks it in the other schema 

There are other x-schema capabilities defined in the literature; we propose to start with these, and add more capabilities as requested. 

### Create x-schema dynamically

An x-schema may exist as a pre-built Petri net, but may also be created programmatically.  All Petri net functions are available via API's in PIPECore; the x-schema project will add mechanisms to simplify the construction of Petri nets that also function as x-schemas.

Suppose that we wish to create an x-schema called Grasp, to model the process of using the hand to grasp an object.  We begin by creating a basic control x-schema:

[[images/basic-control.png]]

### Expand ongoing process as an x-schema 

So far, the Grasp x-schema is completely abstract.  The main action of Grasp involves closing the hand around the target object.  Suppose we have a previously built x-schema, Close_hand, which we will invoke as the ongoing process of Grasp.  Grasp will be the [parent](https://github.com/sjdayday/PIPECore/wiki/Hierarchical-Nets) Petri net, and Close_hand will be a child Petri net.  This means linking a set of Grasp's components, the Ongoing state and its prior and successor transitions, Start and Finish, with the Close_hand x-schema:  

[[images/grasp1.png]]
 
Specifically, by convention we use the parent's Start transition to drive the marking both of the Ongoing state in the parent Petri net, and the Enabled state in the child Petri net (Close_hand).  Also by convention we use the Done place in the child Petri net (Close_hand) as an input arc to the Finish transition in the parent Petri net (Grasp), such that marking the Done place in Close_hand, in combination with the existing marking in Ongoing in Grasp, will cause the Grasp Finish transition to fire.  

This is implemented through the use of [merge places](https://github.com/sjdayday/PIPECore/wiki/Hierarchical-Nets#interface-merge-places).  A place (state) in the child Petri net is added to the interface of that Petri net,  which is called the "home" Petri net for that place.  We call such a place a "merge place" -- a place that allows two Petri nets to be merged into a single large Petri net at execution time.  A home place is then available to be added to other Petri nets -- by default, those that are parents of the home Petri net.  A merge place that is added to a Petri net other than its home is an "away" place.  In our example, the Enabled place (P0) in Close_hand becomes a home place, and a corresponding away place is added to Grasp (Close_hand.P0), and connected to the Start transition via an outbound arc.  _Currently in PIPECore, merge places are implemented using place ids  rather than place names, hence the example refers to P0 rather than Enabled, etc.  As our approach to general x-schemas makes extensive use of place names, support for addressing places uniquely by name will need to be added to PIPECore._    

[[images/grasp2.png]]

At execution time, the Grasp and Close_hand Petri nets are converted to a single executable Petri net.  The away places are dropped from the net, and the arcs to or from the away places are re-drawn to or from the home places.  To establish unique ids in the executable Petri net, the ids are prefixed with the Petri net names, in hierarchical sequence.  In the example below, this has been shown only for the two home places, Grasp.Close_hand.P0 and Grasp.Close_hand.P4. 

[[images/grasp3.png]]


  

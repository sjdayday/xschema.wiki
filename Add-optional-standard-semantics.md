[home](https://github.com/sjdayday/xschema/wiki/Home)
<br>
[back](Expand single transition)

Depending on the details of a domain, we may need additional logic, much of which may be available through the optional standard semantics.  If we look at the details of the Close_hand x-schema, we note that its ongoing process starts by invoking an [external transition](https://github.com/sjdayday/PIPECore/wiki/External-Interfaces#external-transitions), CloseExternalTransition.  Perhaps in turn this external transition sends a message to a robotic component or simulator to begin the movements to close the hand.  The transition completes execution and the Closing place is marked.  At some later time, the hand movement completes normally, and the robotic component or simulator updates an [external place](https://github.com/sjdayday/PIPECore/wiki/External-Interfaces#external-places), Close_sensed.  All the inputs to the Finish transition are now marked, so Close_hand is Done. 

[[images/close_hand.png]]      





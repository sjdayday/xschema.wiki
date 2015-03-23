[home](https://github.com/sjdayday/xschema/wiki/Home)
<br>
[back](Expand single transition)

Depending on the details of a domain, we may need additional logic, much of which is available through the optional standard semantics.  If we look at the details of the Close_hand x-schema, we note that its ongoing process starts by invoking an [external transition](https://github.com/sjdayday/PIPECore/wiki/External-Interfaces#external-transitions), CloseExternalTransition.  Perhaps in turn this external transition sends a message to a robotic component or simulator to begin the movements to close the hand.  The transition completes execution and the Closing place is marked.  At some later time, the hand movement completes normally, and the robotic component or simulator updates an [external input place](https://github.com/sjdayday/PIPECore/wiki/External-Interfaces#external-places), Close_sensed.  All the inputs to the Finish transition are now marked, so Close_hand is Done. 

[[images/close_hand.png]]   

This flow handles normal processing, but to be realistic needs some ability to handle errors.  Perhaps Close_hand sometimes misses the target object, an event that is detected by the robotic component or simulator.  We add a Missed external input place, and use the standard Suspend semantics to interrupt the ongoing process.  When the Missed place is marked, the Suspend transition will fire, and Close_hand will be Suspended.

[[images/grasp4.png]]   
  




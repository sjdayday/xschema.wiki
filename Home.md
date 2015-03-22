## Executable Schemas

The xnet project will implement simulation semantics as executable schemas (x-schemas) over the basic Petri net functions provided by [PIPECore](https://github.com/sarahtattersall/PIPECore/tree/hierarchical-nets). Executable schemas model process control as "_parameterized_ routines with internal state that execute when invoked" ([Narayanan, 1997](http://scholar.google.co.uk/scholar?hl=en&as_sdt=0,5&cluster=16266497797916872134)); see
([Naraynan, 2010](http://www.chaz.org/Courses/Sapir_Whorf/counterfactuals_and_innovation.pdf)) or ([Barrett, 2010](http://leon.barrettnexus.com/papers/leon-barrett-dissertation.pdf)).

### Simulation Semantics 

We propose to start with the general control schema from Narayanan ([2010](http://www.chaz.org/Courses/Sapir_Whorf/counterfactuals_and_innovation.pdf)):
[[images/general-controller.png]]

The basic control flow passes through these states:
* enabled:  the x-schema is activated; evaluation of its necessary preconditions can begin
* ready: the preconditions have been met; execution of the main process can begin
* ongoing: execution of the main process is in progress, and is pending completion
* done:  execution is complete; the x-schema exits

The transitions between states are also named:
* prepare: evaluate the 
* start: 
* finish: 

 
We propose that these core steps are present in every x-schema: 
[[images/basic-control.png]]

Depending on the details of the process being modeled 
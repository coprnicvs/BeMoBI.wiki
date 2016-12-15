# Subject Representations

Currently the subject is represented through a [SubjectController](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Scripts/VRSubjectController.cs)script and [several Controller implementations](https://github.com/xfleckx/BeMoBI/tree/master/Assets/Scripts/Controls) for manipulating Body and Head movement. It uses basically a CharacterController-Component to get connected to Unitys physic layer.
_This was actually not a good idea and should be changed when the experiment will receive a major update. A better approach would be the use of different Subject prefabs which could be implemented in several ways except one common interface.
The SubjectController component should be the thing the rest of the experiment could talk to._




# Paradigm (Experiment) Implementation
Often a componten called GameController gets involved in controlling an application build in Unity.
When implementing an Experiment I thought I should call the thing which runs the logic for the experiment:
[Paradigm Controller](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ParadigmController.cs) 

But that was just the top of the iceberg. :)

## Conditions

## Trials


# Data Recording
The first implementation uses the Lab Streaming Layer (LSL) library for transferring timeseries and marker data to persistence and post hoc analysis. 
See the [LSL4Unity](https://github.com/xfleckx/LSL4Unity) for more information.
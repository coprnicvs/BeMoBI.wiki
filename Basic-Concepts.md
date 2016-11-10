# Subject Representations

Currently the subject is represented through a [SubjectController](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Scripts/VRSubjectController.cs)script and [several Controller implementations](https://github.com/xfleckx/BeMoBI/tree/master/Assets/Scripts/Controls) for manipulating Body and Head movement.

The Subject prefab consists basically of a CharacterController to get connected to Unitys physic layer.

The paradigm logic uses the Collider of the subject to get messages when it passes virtual areas (other colliders).

# Paradigm (Experiment) Implementation
See the [Paradigm Controller](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ParadigmController.cs) as an example of how a paradigm get's managed on differend abstraction layers.

## Conditions

## Trials

# Build the Experiment



# Data Recording
The first implementation uses the Lab Streaming Layer (LSL) technologie for transfering timeseries and marker data to persistence and post hoc analysis. See the [LSL4Unity](https://github.com/xfleckx/LSL4Unity) for more informations.
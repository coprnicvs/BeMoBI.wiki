# General information
This is an open source example of an spatial navigation experiment implemented in Unity. 
The following documentation provides an overview on how things are intended to and how they actually work.
Regarding to the fact that it is open source and a demonstrator, you should not expect that every detail is explained within this documents.
Take a look at the code it should speak for it self and it is intended to be an example, feel free to modify the code to learn how it behaves.

# Paradigm (Experiment) Implementation
Often a componten called GameController gets involved in controlling an application build in Unity.
When implementing an Experiment I thought I should call the thing which runs the logic for the experiment:
[Paradigm Controller](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ParadigmController.cs) implemented as a component (MonoBehavior) it is hosted by a
GameObject within the scene implementing the experiment. See the following image.

![Showing the components of the experiment](img/experimentController.PNG)

Choose the _Open Control Window_ to get access to a UI for controlling the experiment when it runs in the UnityEditor. 
Use the _Open Configuration Window_ to configure the current loaded configuration or to create a new one. See [[the detailed description|Configuring-and-Extending-the-Experiment]] for further details.

## Conditions
All Conditions are represented and controlled by a [ConditionController](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ConditionController.cs).
- Represented means, there is a single GameObject hosting a instance of the ConditionController script.
- Controlling means, the ConditionController [initializes](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ConditionController.cs#L84) 
and uses the current [loaded configuration](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ConditionConfiguration.cs) to create the procedure of the experiment 
by creating an [InstanceDefinition](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ParadigmModel.cs). 
This is done by using a separated [class](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ParadigmModelFactory.cs) implementing
the logic to create the specific procedure for the subject.

Within this implementation the ConditionController is also [configuring the virtual Scene](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ConditionController.cs#L145).
Furthermore, it [selects and starts](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ConditionController.cs#L179) the next trial.

See [[the detailed description|Configuring-and-Extending-the-Experiment]]  on how to change the configuration.

## Trials
Since the last section describes mainly for configuration and some basic operations. 
The actual logic of the experiment is controlled by the Trial implementation.
See the [[detailed description |Implement-the-Trial-Logic]] for more information. 

# Subject Representations

Currently the subject is represented through a [SubjectController](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Scripts/VRSubjectController.cs)script and [several Controller implementations](https://github.com/xfleckx/BeMoBI/tree/master/Assets/Scripts/Controls) for manipulating Body and Head movement. It uses basically a CharacterController-Component to get connected to Unitys physic layer.

_This was actually not a good idea and should be changed when the experiment will receive a major update. A better approach would be the use of different Subject prefabs which could be implemented in several ways except one common interface.
The SubjectController component should be the thing the rest of the experiment could talk to._

# Data Recording
The first implementation uses the Lab Streaming Layer (LSL) library for transferring timeseries and marker data to persistence and post hoc analysis. 
See the [LSL4Unity](https://github.com/xfleckx/LSL4Unity) for more information.

## Marker for timeseries
A important information is the location of the marker produced by this experiment.
All markers are collected within the [MarkerPattern class](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/MarkerPattern.cs).
This class is a custom implementation for this experiment and is not intended to become a general approach.
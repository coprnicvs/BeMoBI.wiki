# Basic concept
Currently the subject is represented through a [SubjectController](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Scripts/VRSubjectController.cs)script and [several Controller implementations](https://github.com/xfleckx/BeMoBI/tree/master/Assets/Scripts/Controls) for manipulating Body and Head movement.

The Subject prefab consists basically of a CharacterController to get connected to Unitys physic layer.

The paradigm logic uses the Collider of the subject to get messages when it passes virtual areas (other colliders).
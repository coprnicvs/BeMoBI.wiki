# Understanding how the logic of a trial works

The following description links to sections (methods) within the source code to simplify the overall explanation and enable the ready to navigate efficient through the example code.

A trial is or should be a very simple procedure. 
It's implemented as a dedicated script so unity understands it as component and you could make use of all possibilities like using Coroutines.
It's has three main parts.

Setup
-
[Initialize the trial](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L81) by
Choose a maze and it's path and the corresponding object from the object pool.

Start
-
1. Enable these things in the 3D Scene and disable all things not necessary.
2. Activate the [StartPoint](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L338)
3. Wait for the Virtual Subject [Entering the StartPoint](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L352)

Run
-
0. [React on the Event](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L387) created by the StartPoint whenever the virtual Subject passing it.
1. Starting the Trial means [show the object](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L323) and [open the door and let the virtual subject pass in the maze](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L182).
2. [React on Events produced](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L474) by the units which get passed by the subject navigating through the maze.
3. Hopefully the Subject finds [the end of the path](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L505)
4. Wait for the [button press](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L358)
5. [Show the object](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L558) and [switch to the mode of the trial that sends the subject home to the StartPoint](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L581)


Don't be afraid, all others methods within the Trial class are just little helpers :)

Finish
-
1. if the subject has [reached the Endpoint](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L392), produce a Event (_Finished_) to signal the ConditionController that the Trial is done.
2. the [Cleanup procedure](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Trial.cs#L678) (a method of course) get called by the ConditionController 


# Difference between Training und Experiment

Since these trial types are nearly equal except of how the path is represented, these are subclasses of the Trial class.
Training overrides the [SetReady](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Training.cs#L15) Method to enable the lightning.
The Experiment overrides also [SetReady](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Experiment.cs#L15) while disabling the lightning to hide the path.

# Implement a new type of Trial

Implementing an alternative trial behavior could be done by deriving a [new Trial class from Trial class like it was done with the Experiment Trial](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Experiment.cs#L8).
Sure you need another GameObject for that new Trial Script. Furthermore, you need to add the new Trial Type [to the Configuration](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ParadigmModelFactory.cs#L58-L59) and [the ConditionController](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ConditionController.cs#L223-L231).
See also [[Configuring-and-Extending-the-Experiment| Configuring the Experiment]] for more infos on how to change the properties of the paradigm.
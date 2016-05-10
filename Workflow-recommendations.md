# Working with prefabs

**Copy prefabs if you change somethings:**
Always make a copy of a prefab if you want to modify and/or reuse an existing one in a new scene!
You will mess things up for other users of the prefab if you change it (even you are working on your own branch)

**Make sure that your referenced components are 

# Using Namespaces for your scripts!

Likely, it will happen that you write your trail implementations as MonoBehaviors with the Names "Training", Experiment" etc. and another Researcher will also write scripts with such names. The project will not compile if you have scripts with the same names. Avoid name collisions by using dedicated namespaces like e.g.:

    namespace Assets.YourParadigmName.Trials
    {
       public class Training : MonoBehavior {
       ....
       }
    }


# Working with Framework components and third party libraries

**DOGMA:** do not change scripts from third party libraries!

If you want to modify a script coming from a other package, you should consider to either (1) inherit your script from the original one or (2) make a copy of it into your own __Scripts__ subfolder and put your own namespace on it! 

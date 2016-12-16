# Using the configuration
Configurations are represented through [a class](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ParadigmConfiguration.cs) containing all properties of the experiment which could be changed without breaking the logic.
There is a second level of the configuration which describes the [configuration of a Condition](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ConditionConfiguration.cs).
the following image shows the user interface for changing the configuration.

![Showing the components of the experiment](img/ConditionConfiguration.PNG)

**You have to click the Apply Settings to Condition '<Name>' Button** 

The configuration gets saved as an Asset. See this [example](https://github.com/xfleckx/BeMoBI/blob/master/Assets/SearchAndFind_Config.json).


# Extending the configuration

You can extend the configuration just through adding new properties to the ConditionConfiguration.
It's recommended to use only simple data types like Strings, floats, Vector2/3/4 etc. Unity is able to serialize also more complex types but therefor you need to implemented dedicated classes to serialize more complex properties.
See the [implementation describing which mazes and which paths are used within a condition](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ConditionConfiguration.cs#L105-L121) as an example.

Don't forget to add the logic necessary to configure whatever you want to be configured within the [method](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/ConditionController.cs#L145-L172) which is responsible for that.
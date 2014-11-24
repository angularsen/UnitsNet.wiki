So you want to add a unit or unit class that is not yet included in Units.NET? 
Great! Let me show you how.

## Code Style
* Use the [ReSharper plugin](http://www.jetbrains.com/resharper/‎) to format the code. The settings are checked into the repository and will be loaded automatically.
* If you don't use ReSharper, at least follow the same conventions as in the existing code.

## GitHub Basics
I assume you already know the basics of GitHub. If not, take a look here:
* [Forking](https://help.github.com/articles/fork-a-repo)
* [Sending a pull request](https://help.github.com/articles/using-pull-requests)

If you still have any questions, please don't hesitate to contact me.

## Quick Summary of Steps
Units.NET uses PowerShell + JSON templates to simplify the process of adding new units and unit classes.

Requirements:
* PowerShell 3.0

Example pull request: [Add units of information](https://github.com/InitialForce/UnitsNet/pull/35)

1. **Add or modify JSON file for unit class**
  * Place in [Src/Scripts/UnitDefinitions](https://github.com/InitialForce/UnitsNet/tree/develop/Src/Scripts/UnitDefinitions)
  * See how other units are defined as reference
2. **Run GenerateUnits.ps1** to generate unit classes, unit enumerations and base class for tests
3. **Reopen solution** to load all new files
4. **Fix compile errors** by newly generated code in test base class
  * Override the missing abstract properties in the unit test classes you added units for
5. **Run tests**
  * Make sure all the tests pass. You need NUnit, ReSharper or a similar tool to run. 
  * The only exceptions are localization tests for other languages. I consider these optional for now as they are actively maintained by members native to the languages.
6. **Send pull request**

## Logarithmic Units ##
Units.NET supports logarithmic units through the use of two simple JSON attributes: `Logarithmic` and `LogarithmicScalingFactor` (optional -- assumed to be `1` if not defined). `LogarithmicScalingFactor` is used to provide a scaling factor in the logarithmic conversion. For example, a scaling factor of `2` is required when implementing the ratio of the squares of two field amplitude quantities such as voltage. In most cases `LogarithmicScalingFactor` will be `1`. 

To create a logarithmic unit, follow the same steps from the previous section making the following adjustments:

Step 1. Add the `Logarithmic` JSON attribute to the JSON file, preferably after `BaseUnit`, and declare a value of `True`. `LogarithmicScalingFactor` is optional and assumed to be `1` if not defined.

Step 4. Provide custom implementations for logarithmic addition and subtraction unit tests. See [LevelTests.cs](https://github.com/InitialForce/UnitsNet/blob/develop/Tests/CustomCode/LevelTests.cs) for an example.

Refer to [Level.json](https://github.com/InitialForce/UnitsNet/tree/develop/Src/Scripts/UnitDefinitions/Level.json) as an example implementation of logarithmic units.
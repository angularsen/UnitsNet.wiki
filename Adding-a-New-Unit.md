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
6. Send pull request
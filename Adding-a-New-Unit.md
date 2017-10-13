So you want to add a unit or unit class that is not yet included in Units.NET? 
Great! Let me show you how.

## Code Style
* If you have the [ReSharper plugin](https://www.jetbrains.com/resharper) installed, there are code formatting settings checked into the repository that will take effect automatically.
* If you don't use ReSharper, at least follow the same conventions as in the existing code.

## GitHub Basics
I assume you already know the basics of GitHub. If not, take a look here:
* [Forking](https://help.github.com/articles/fork-a-repo)
* [Sending a pull request](https://help.github.com/articles/about-pull-requests/)

If you still have any questions, please don't hesitate to contact me.

## Quick Summary of Steps
Units.NET uses PowerShell + JSON templates to simplify the process of adding new units and unit classes.

Requirements:
* PowerShell 3.0

Example pull request: [Add units of information](https://github.com/anjdreas/UnitsNet/pull/35)

1. **Add or modify JSON file for unit class**
  * Place in [UnitsNet/UnitDefinitions](https://github.com/anjdreas/UnitsNet/blob/master/UnitsNet/UnitDefinitions/)
  * See how other units are defined as reference
  * Conventions:
    * Multiply for `FromBaseToUnit` and divide for `FromUnitToBase`, so that `Length.Centimeter` is defined as `"FromBaseToUnit": "x*100"` and `"FromUnitToBase": "x/100"` where base unit is `Meter`
    * Prefer `1e3` and `1e-5` notation instead of `1000` and `0.00001`
    * Prefer a constant if the conversion factor is finite and well known (`Inch FromUnitToBase: x*2.54e-2`)
    * Prefer a calculation if the conversion factor is infinite (`PrinterPoint FromUnitToBase: (x/72.27)*2.54e-2`)
2. **Run GenerateUnits.bat** to generate unit classes, unit enumerations and base class for tests
3. **Reopen solution** to load all new files
4. **Fix generated test stubs** to resolve compile errors tests
  * Override the missing abstract properties in the unit test class (ex: [LengthTests.cs](https://github.com/anjdreas/UnitsNet/blob/master/UnitsNet.Tests/CustomCode/LengthTests.cs#L35))
  * Use a good source for choice of conversion factors, with preferably **at least 7** [significant figures](https://en.wikipedia.org/wiki/Significant_figures) where possible.
  * Use constants, not calculations, preferably from a reliable source that is easy to verify later
  * Triple-check the number you write here, this is **the most important piece**.
  * Example: `InchesInOneMeter` in [LengthTests.cs](https://github.com/anjdreas/UnitsNet/blob/master/UnitsNet.Tests/CustomCode/LengthTests.cs#L35)
    * I find the conversion factor to be `39.37007874` from an online unit conversion calculator, it has 10 significant figures so that is plenty
    * I add the code: `protected override double InchesInOneMeter => 39.37007874;`
    * I Google to double-check: `Inches In OneMeter` and it tells me `1 Meter = 39.3701 Inches` (Google typically has fewer significant figures)
    * I check again by intuition, is there really around 40 inches in a meter? Yes, sounds about right.
5. **Run tests**
  * Make sure all the tests pass. You need NUnit, ReSharper or a similar tool to run. 
  * The only exceptions are localization tests for other languages. I consider these optional for now as they are actively maintained by members native to the languages.
6. **Send pull request**

## Logarithmic Units ##
Units.NET supports logarithmic units by adding `Logarithmic` and `LogarithmicScalingFactor` (optional) properties. 

* `LogarithmicScalingFactor` is used to provide a scaling factor in the logarithmic conversion. For example, a scaling factor of `2` is required when implementing the ratio of the squares of two field amplitude quantities such as voltage. In most cases `LogarithmicScalingFactor` will be `1`. 

To create a logarithmic unit, follow the same steps from the previous section making the following adjustments:

Step 1. Add property `"Logarithmic": "True"` to the JSON file, just after `BaseUnit`. `LogarithmicScalingFactor` defaults to `1` if not defined.

Step 4. Provide custom implementations for logarithmic addition and subtraction unit tests. See [LevelTests.cs](https://github.com/anjdreas/UnitsNet/blob/master/UnitsNet.Tests/CustomCode/LevelTests.cs) for an example.

Refer to [Level.json](https://github.com/anjdreas/UnitsNet/blob/master/UnitsNet/UnitDefinitions/Level.json) as an example implementation of logarithmic units.
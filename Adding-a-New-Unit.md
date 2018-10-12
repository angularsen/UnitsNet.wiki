So you want to add a unit or a new quantity that is not yet included in Units.NET? 
Great! Let me show you how.

## Requirements
In order to build and run tests locally you need to have some tools installed.

### Generate code
This is required for running `generate-code.bat`.

* PowerShell 3.0

### Build and run tests
This is required for building and running tests, either with Visual Studio of from commandline with `dotnet` tooling.

* Visual Studio 2017 (the Community edition is free)
* [`.NET Core SDK 1.1.7`](https://www.microsoft.com/net/download/dotnet-core/sdk-1.1.7) (`netstandard` targets, we should probably move to `2.x` SDK soon)
* Optional: [`Windows 10 SDK 10.0.16299.0`](https://developer.microsoft.com/nb-no/windows/downloads/windows-10-sdk) for `UWP C#, VB, JS` and for `C++` (`WindowsRuntimeComponent` target, you can add this component with Visual Studio Installer)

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

Example pull request: [Add units of information](https://github.com/anjdreas/UnitsNet/pull/35)

### 1. Add or modify JSON file for unit class
  * Place in [Common/UnitDefinitions](https://github.com/angularsen/UnitsNet/tree/master/Common/UnitDefinitions)
  * See how other units are defined as reference
  * Conventions:
    * Multiply for `FromBaseToUnit` and divide for `FromUnitToBase`, so that `Length.Centimeter` is defined as `"FromBaseToUnit": "x*100"` and `"FromUnitToBase": "x/100"` where base unit is `Meter`
    * Prefer `1e3` and `1e-5` notation instead of `1000` and `0.00001`
    * Prefer a constant if the conversion factor is finite and well known (`Inch FromUnitToBase: x*2.54e-2`)
    * Prefer a calculation if the conversion factor is infinite (`PrinterPoint FromUnitToBase: (x/72.27)*2.54e-2`)
    * For irrational (infinite) conversion factors, use 12 [significant figures](https://en.wikipedia.org/wiki/Significant_figures) or as many as you can if less

### 2. Run [generate-code.bat](https://github.com/angularsen/UnitsNet/blob/master/generate-code.bat)
to generate unit classes, unit enumerations and base class for tests.

### 3. Reopen solution to load all new files
This step _might_ no longer be necessary, I think Visual Studio 2017 and the new .csproj format automatically loads new files automatically.

### 4. Fix generated test stubs to resolve compile errors tests
  * Override the missing abstract properties in the unit test class (ex: [LengthTests.cs](https://github.com/anjdreas/UnitsNet/blob/master/UnitsNet.Tests/CustomCode/LengthTests.cs#L35))
  * Specify value as a constant, not a calculation, with preferably **at least 7** [significant figures](https://en.wikipedia.org/wiki/Significant_figures) where possible.
  * Triple-check the number you write here, this is **the most important piece** as it verifies your conversion function in the .JSON file
  * Example: `InchesInOneMeter` in [LengthTests.cs](https://github.com/anjdreas/UnitsNet/blob/master/UnitsNet.Tests/CustomCode/LengthTests.cs#L35)
    * I find the conversion factor to be `39.37007874` from an online unit conversion calculator, it has 10 significant figures so that is plenty
    * I add the code: `protected override double InchesInOneMeter => 39.37007874;`
    * I Google to double-check: `Inches In OneMeter` and it tells me `1 Meter = 39.3701 Inches` (Google typically has fewer significant figures)
    * If Google can't help me, I find a second source to confirm the conversion factor (another conversion website, wikipedia, Wolfram Alpha etc)
    * I check again by intuition, is there really around 40 inches in a meter? Yes, sounds about right.

### 5. Run tests
Make sure all the tests pass. 
Either run [build.bat](https://github.com/angularsen/UnitsNet/blob/master/build.bat) or run the tests from within Visual Studio with ReSharper or the built-in test runner.

### 6. Create pull request
Follow GitHub's documentation on how to create pull requests.
https://help.github.com/articles/creating-a-pull-request/

## Logarithmic Units ##
Units.NET supports logarithmic units by adding `Logarithmic` and `LogarithmicScalingFactor` (optional) properties. 

* `LogarithmicScalingFactor` is used to provide a scaling factor in the logarithmic conversion. For example, a scaling factor of `2` is required when implementing the ratio of the squares of two field amplitude quantities such as voltage. In most cases `LogarithmicScalingFactor` will be `1`. 

To create a logarithmic unit, follow the same steps from the previous section making the following adjustments:

Step 1. Add property `"Logarithmic": "True"` to the JSON file, just after `BaseUnit`. `LogarithmicScalingFactor` defaults to `1` if not defined.

Step 4. Provide custom implementations for logarithmic addition and subtraction unit tests. See [LevelTests.cs](https://github.com/anjdreas/UnitsNet/blob/master/UnitsNet.Tests/CustomCode/LevelTests.cs) for an example.

Refer to [Level.json](https://github.com/angularsen/UnitsNet/tree/master/Common/UnitDefinitions/Level.json) as an example implementation of logarithmic units.
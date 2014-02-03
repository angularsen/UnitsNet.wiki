So you want to add a unit or unit class that is not yet included in Units.NET? 
Great! Let me show you how.

## Code Style
* Follow the code style of the existing code.
* The general convention is C# formatting as dictated by [ReSharper](http://www.jetbrains.com/resharper/‎).
* Add the copyright notice at the top of the file for new files.

## GitHub Basics
I assume you already know the basics of GitHub. If not, take a look here:
* [Forking](https://help.github.com/articles/fork-a-repo)
* [Sending a pull request](https://help.github.com/articles/using-pull-requests)

If you still have any questions, please don't hesitate to contact me.

## Quick Summary of Steps
Units.NET uses [T4 templates](http://www.hanselman.com/blog/T4TextTemplateTransformationToolkitCodeGenerationBestKeptVisualStudioSecret.aspx) to simplify the process of adding new units and unit classes.

Requirements:
* Visual Studio 2010 or later

Example commit: [Added microgram and nanogram mass units.](https://github.com/InitialForce/UnitsNet/commit/817709fc4ab961f4048850509681363f03c8523e)

1. **Add unit class attribute** if not already exists
  * Derive from UnitAttribute and place in Attributes.cs
  * Use first paragraph of Wikipedia description or similar in XML doc \<summary\> tag.
  * Choose a BaseUnit, preferably the default SI or metric unit.
2. **Add unit enums** to [Unit.cs](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/Units.cs). See below for examples.
3. **Regenerate implementations**
  1. Build all
  2. "Run Custom Tool" on all .tt template files in _UnitsNet.net35\GeneratedCode\_ (you can multi-select).
  3. Optional, reload solution or projects to fix any missing newly generated files in the other projects. **Do not** manually include them as it will overwrite the projects' include definitions.
4. **Regenerate tests**
  1. Build all
  2. "Run Custom Tool" on all .tt template files in _UnitsNet.Tests.net35\GeneratedCode\_ (you can multi-select).
  3. Implement missing test cases
    1. If you added a unit class (MyUnit) in step 1, add a corresponding class MyUnitTests in CustomCode folder and inherit from MyUnitTestsBase.
    2. You should have one or more compile errors by now. 
    3. Override the missing abstract properties in the unit test classes you added units for. If you added mass units this would be _UnitsNet.Tests.net35\CustomCode\MassTests.cs_.
5. **Add unit abbrevations**
  1. Add unit abbreviations in UnitSystem.CreateCultureInvariants()
  2. Optionally add localization for other languages. I do not require this, but it's great if you do.
6. **Run tests**
  1. Make sure all the tests pass. You need NUnit, ReSharper or similar tool to run. The only exceptions are localization tests for other languages. I consider these optional for now as they are actively maintained by members native to the languages.

## Units.cs Code Style
Adding the unit enum to [Unit.cs](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/Unit.cs "Unit.cs") is just about the only coding you will do, and it is very important to get it right. 

* Tag the unit enum with the correct unit class **attribute**, see examples below.
* Use **singular form** when naming the unit enum, such as Meter, Kilometer and Pascal.
* Each class of units is wrapped in a **#region**, such as Length, Mass and Temperature.
* **Group** units by metric, imperial, US or other and add title as **comment**.
* Order the units of each group by either
  * **descending scale** where that is intuitive, such as for Tonne, Kilogram, Hectogram mass units or..
  * **alphabetically** if the scale order is not intuitive, such as Atmosphere, Bar, Torr.

## Understanding Unit Attributes
All unit classes have their own unit attribute, such as [LengthAttribute](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/Attributes/Attributes.cs). This is used to tag unit enums so they are included when generating code and test code.

### What is Generated
As an example, when adding the Kilometer unit enum tagged with the `[Length]` attribute, this will cause the following changes when regenerating:

Implementations:
* [Length](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/Generated%20Code/LengthUnit.g.cs): Add `Kilometers` property and `FromKilometers()` method.
* [UnitConverter](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/Generated%20Code/UnitConverter.g.cs): Add switch-cases for dynamically converting to/from kilometers in `Convert()` and `TryConvert()` methods.

Tests:
* [UnitConverterTests](https://github.com/InitialForce/UnitsNet/blob/master/Tests/Generated%20Code/UnitConverterTests.g.cs): Add test cases for converting to/from kilometers using `Convert()` and `TryConvert()`.
* [LengthTestsBase](https://github.com/InitialForce/UnitsNet/blob/master/Tests/Generated%20Code/LengthTestsBase.g.cs): Add `abstract KilometersInOneMeter { get; }`, to be manually implemented in `LengthTests`, as well as add test cases for `Kilometers` property and `FromKilometers()` method.
* [UnitValueTests](https://github.com/InitialForce/UnitsNet/blob/master/Tests/Generated%20Code/UnitValueTests.g.cs): Add test cases for dynamically converting to/from kilometers in [UnitValue](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/UnitValue.cs) representation.

### Examples of Using Attributes
```C#
public enum Unit
{
    // ...
    [Length(slope: 1000, pluralName: "Kilometers")] Kilometer,
    [Length(1e3)] Kilometer,
    [Temperature(slope: 1, offset: 273.15, pluralName: "DegreesCelsius")] DegreeCelsius,
    // ...
}
```
Lines 1 and 2 are identical and the latter is the preferred form when plural name and offset is not needed.

**Slope** is the only required parameter. For most conversions this is the constant you multiply the unit by to convert to the base unit. So for Kilometer unit, we multiply kilometers by 1000, or 1e3, to get meters for the same length. The term slope comes from [linear functions](http://en.wikipedia.org/wiki/Linear_function) of the form `y = ax+b`, which is used internally to convert between units. However, for simple conversions when multiplying by a factor, that means `b=0` and so the slope constant `a` equals the conversion factor. See example on linear functions for temperature units below.

**Plural name** is optional and defaults to appending "s" to the unit name. Line 3 in the code above shows an example where specifying plural name is necessary, because Celsiuss is not a valid plural form.

#### Linear functions ####

Certain units, such as temperature units, have a linear function `y=ax+b` when converting between them. For example, converting Fahrenheit to Kelvin (the base unit) has the following equation:
`[K] = ([°F] + 459.67) × 5⁄9` (source: [wikipedia](http://en.wikipedia.org/wiki/Conversion_of_units_of_temperature))

The `[Temperature]` attribute has two numerical inputs, `slope` and `offset`, that correspond to `a` and `b` respectively in the linear function. To define the Fahrenheit unit, we must first convert its equation to the form `y=ax+b` with `y` as the value in the base unit.

```
[K] = ([°F] + 459.67) × 5⁄9 
[K] = 5⁄9 × [°F] + 459.67 × 5⁄9 
  y = ax + b, 
where
  y = [K] (base unit)
  x = [°F] (new unit)
  a = 5/9
  b = 459.67 × 5⁄9
```

The resulting Fahrenheit unit enum:
```C#
[Temperature(slope: 5d/9, offset: 459.67*5d/9, pluralName: "DegreesFahrenheit")] DegreeFahrenheit,
```

Note the `d` postfix on numbers to avoid [integer division](http://stackoverflow.com/a/10851301/134761).
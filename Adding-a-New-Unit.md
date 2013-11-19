So you want to add a unit that is not yet included in Units.NET? 
Great! Let me show you how.

If you are looking for how to add a new class of units, such as Length, Mass and Temperature, then go [here](https://github.com/InitialForce/UnitsNet/wiki/Adding-a-New-Class-of-Units).

## Code Style
* Follow the code style of the existing code.
* The general convention is C# formatting as dictated by [ReSharper](http://www.jetbrains.com/resharper/‎).
* Add the copyright notice at the top of the file for new files.

## GitHub Basics
I assume you already know the basics of GitHub. If not, take a look here:
* [Forking](https://help.github.com/articles/fork-a-repo)
* [Sending a pull request](https://help.github.com/articles/using-pull-requests)

If you still have any questions, please don't hesitate to contact me.

## Quick Summary
Units.NET uses [T4 templates](http://www.hanselman.com/blog/T4TextTemplateTransformationToolkitCodeGenerationBestKeptVisualStudioSecret.aspx) to simplify the process of adding new units and unit classes.

1. Add unit class attribute if not already exists
  * Derive from UnitAttribute and place in Attributes.cs
  * Use first paragraph of Wikipedia description or similar as XmlDocSummary value.
  * Choose the default SI or metric unit as BaseUnit.
2. Add unit enums to [Unit.cs](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/Units.cs). See below for examples.
3. Regenerate implementations
  1. Build all
  2. Right click and click "Run Custom Tool" on _UnitsNet.net35\Generated Code\\_\_Regenerate.tt
4. Regenerate tests
  1. Build all
  2. "Run Custom Tool" on all .tt template files in _UnitsNet.Tests.net35\Generated Code\_ (you can multi-select).
5. Implement missing test cases
  1. You should have one or more compile errors by now. 
  2. Override the missing abstract properties in the unit test classes you added units for, for example _UnitsNet.Tests.net35\Custom Code\MassTests.cs_.

## Units.cs Code Style
Adding the unit enum to [Unit.cs](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/Unit.cs "Unit.cs") is just about the only coding you will do, and it is very important to get it right. 

* Tag the unit enum with the correct unit class **attribute**, see examples below.
* Use **singular form** when naming the unit enum, such as Meter, Kilometer and Pascal.
* Each class of units is wrapped in a **#region**, such as Length, Mass and Temperature.
* **Group** units by metric, imperial, US or other with a comment title.
* Order the units of each group by either
  * **descending scale** where that is intuitive, such as for Tonne, Kilogram, Hectogram mass units or..
  * **alphabetically** if the scale order is not intuitive, such as Atmosphere, Bar, Torr.

## Understanding Unit Attributes
All unit classes have their own unit attribute, such as LengthAttribute and MassAttribute. This is used to tag unit enum values in order to include them when generating code and test code.

As an example, when adding Kilometer unit enum tagged with [Length] attribute, this will cause the following changes when regenerating:
* Length: Add Kilometers property and FromKilometers() method.
* UnitConverter: Add switch-cases for converting to/from Kilometer in Convert() and TryConvert() methods.
* UnitConverterTests: Add test cases for converting to/from Kilometer unit using Convert/TryConvert.
* LengthTestsBase: Add abstract KilometersInOneMeter getter property, to be manually implemented in LengthTests, as well as add test cases for Kilometers property and FromKilometers() method.

The unit attribute has a few properties that are important when generating code, but only a few of them are set per unit value.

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
1) and 2) are identical and 2) is the preferred form when plural name and offset is not needed.

**Slope** is the only required parameter. For most conversions this is the constant you multiply the unit by to convert to the base unit. So for Kilometer unit, we multiply kilometers by 1000, or 1e3, to get meters for the same length. The term slope comes from [linear functions](http://en.wikipedia.org/wiki/Linear_function) of the form `y = ax+b` and is used when converting between units such as temperature. See example below.

**Plural name** is optional and defaults to appending "s" to the unit name. #3 shows an example where specifying plural name is necessary, because Celsiuss is not a valid plural form.

#### Linear functions ####

Certain units, such as temperature units, have a linear function `y=ax+b` when converting between them. For example, converting to Fahrenheit to Kelvin (the base unit) has the following equation:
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
Note the 'd' postfix to ensure double is used and not integer when dividing numbers.
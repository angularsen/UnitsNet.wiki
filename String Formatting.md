## ToString Methods ##

There are three different overloads of the ToString() method to provide a string representation of a value and its units:

### `ToString()` ###
* The default base unit is used.
 * Ex: Length.FromKilometers(5).ToString() // "5,000 m"
* By default, up to two significant digits after the radix point are used, depending on the value and rounding scenario.
 * Ex: Length.FromMeters(1.2345).ToString() // "1.23 m"
 * Ex: Length.FromMeters(0.819999999999).ToString() // "0.82 m"

### `ToString(unit, culture, significantDigitsAfterRadix)` ###
* `unit`: The unit to convert the base value to.
 * Ex: Length.FromMeters(1234).ToString(LengthUnit.Kilometers) // "1.23 km"
* `culture`: An optional culture used for localization and number formatting. The default value is null which corresponds to `InvariantCulture`.
 * Ex: Length.FromMeters(0.12).ToString(LengthUnit.Meters, new CultureInfo("de-DE")) // "0,12 m"
* `significantDigitsAfterRadix`: An optional maximum number of significant digits to display after the radix point. The default value is 2.
 * Ex: Length.FromMeters(1.123456789).ToString(Length.Meter, null, 4) // "1.1235 m"

### `ToString(unit, culture, format, args)` ###
* This overload bypasses the default ToString() formatting. Users have exact control over how a value will be formatted using this overload.
* `unit`: The unit to convert the base value to.
* `culture`: The culture used for localization and number formatting.
* `format`: The [composite string format](http://msdn.microsoft.com/en-us/library/txafckwd%28v=vs.110%29.aspx).
* `args`: The composite string format arguments.

## Default Formatting Behaviour ##
The first two `ToString()` implementations automatically format a value. Depending on the value, one of the following formatting scenarios will be used (where x is the absolute value of the number being formatted):

| Interval | Format | Examples |
|-----------|-----------|-------------|
| `(-∞    ≤ x < 1e-03]` | scientific notation | 1e-04; 2.13e-05 |
| `[1e-03 ≤ x < 1e+03]` | fixed point notation | 0.001; 0.01; 100 |
| `[1e+03 ≤ x < 1e+06]` | fixed point notation with digit grouping  | 1,000; 10,000; 100,000 |
| `[1e+06 ≤ x ≤   +∞)` | scientific notation | 1.1e+06; 3.14e+07 |

The symbols used for digit grouping and radix point are culture-sensitive. The above examples use `CultureInfo.InvariantCulture`.

For more examples, refer to the unit tests in [UnitSystemTests.cs](https://github.com/InitialForce/UnitsNet/blob/develop/Tests/UnitSystemTests.cs).
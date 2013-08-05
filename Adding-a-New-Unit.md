So you want to add a unit that is not yet included in Units.NET? 
Great! Let me show you how.

## Code Style
It is important to follow the coding style. That means the capitalization and pluralization of names, formatting, spacing and so on. I generally stick to the default C# convention as dictated by the ReSharper Visual Studio extension.

If you are unsure, look at similar classes or pieces of code in the project and try to match it. If you are still not sure, don't hesitate to contact me.

Make sure to add the copyright notice at the top of the file if you are creating new files.

## Example: Adding Nanograms to the Existing Mass Class
### 1. Fork and Checkout the Repo
I assume you already know the basics of github and how forking and pull requests work.

### 2. Add Unit Tests
#### [MassTests.cs](https://github.com/InitialForce/UnitsNet/blob/master/Tests/MassTests.cs "MassTests.cs")
Conversion from base unit (kilogram) to new unit:
```C#
public void KilogramToMassUnits()
{
    ...
    Assert.AreEqual(1E12, oneKg.Nanograms);
    ...
}
```

Round-trip conversion:
```C#
public void MassUnitsRoundTrip()
{
    ...
    Assert.AreEqual(1, Mass.FromNanograms(oneKg.Nanograms).Kilograms);
    ...
}
```

#### [UnitConverterTests.cs](https://github.com/InitialForce/UnitsNet/blob/master/Tests/UnitConverterTests.cs "UnitConverterTests.cs")
Dynamic unit conversion:
```C#
public void KilogramToMassUnits()
{
    ...
    Assert.AreEqual(1E12, UnitConverter.Convert(1, Unit.Kilogram, Unit.Nanogram), Delta);
    ...
}
```

### 3. Implement Nanograms in [Mass.cs](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/Mass.cs "Mass.cs")
#### Add Constant for the Ratio 
At the top, define the ratio between nanograms and the base unit. The base unit is the only readonly field in the class, in this case Kilograms.
```C#
private const double NanogramsToKilogramsRatio = 1E-12;
```
This ratio says that 1 nanogram equals 10<sup>-12</sup> or 0.000000000001 kilograms.

#### Add Nanograms Property (plural)
Divide the base unit with the constant to get the nanogram representation of the mass.
Add a short documentation on what the unit means and if possible link to a source that explains the unit in more detail.
```C#
/// <summary>
/// 1 kilogram equals 1E12 nanograms.
/// </summary>
/// <remarks>http://en.wikipedia.org/wiki/Mass</remarks>
public double Nanograms
{
    get { return Kilograms/NanogramsToKilogramsRatio; }
}
```
#### Add FromNanograms() Method (plural)
Multiply the nanogram value with the constant to get the base unit (kilogram) representation, used to create an instance of Mass.
```C#
/// <summary>
/// 1 nanogram equals 1E-12 kilograms.
/// </summary>
/// <remarks>http://en.wikipedia.org/wiki/Mass</remarks>
public static Mass FromNanograms(double ng)
{
    return new Mass(ng*NanogramsToKilogramsRatio);
}
```

### 4. Add Unit Enumeration in [Unit.cs](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/Unit.cs "Unit.cs")

Add a new enumeration for the nanogram unit, near the related units and in the order of increasing magnitude for groups of units where that makes sense.
```C#
public enum Unit
{
    ...
    Milligram,
    Microgram,
    Nanogram,
    ...
}
```

### 5. Implement Dynamic Conversion From/To the New Unit in [UnitConverter.cs](https://github.com/InitialForce/UnitsNet/blob/master/Src/UnitsNet/UnitConverter.cs)

#### Add Switch-Case in TryConvertMass()
```C#
private static bool TryConvertMass(double value, Unit fromUnit, Unit toUnit, out double newValue)
{
    switch (fromUnit)
    {
        ...
        case Unit.Nanogram:
            newValue = Convert(Mass.FromNanograms(value), toUnit);
            return true;
        ...
    }
}
```
#### Add Switch-Case in Convert() for Mass
```C#
private static double Convert(Mass m, Unit toUnit)
{
    switch (toUnit)
    {
        ...
        case Unit.Nanogram:
            return m.Nanograms;
        ...
    }
}
```

### 6. Create pull request
Write a short summary of what you did and what units you added. If you need assistance or have questions, the pull request is a good place to have that discussion and refine the code before it is merged.
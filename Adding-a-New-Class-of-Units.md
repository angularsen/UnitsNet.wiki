So you want to add a new class of units? Great! Let me show you how.

## Example: Adding the Area Class
Let's assume this class didn't already exist, and you want to add units like square meters, square inch and so on. 

Note:
Please read [Adding a New Unit](https://github.com/InitialForce/UnitsNet/wiki/Adding-a-New-Unit) first as this article will only cover the extra steps needed.

## UnitConverterTests.cs
Test dynamic conversion from the base unit (square meters) to all the other area units.
```C#
[Test]
public void SquareMeterToAreaUnits()
{
    Assert.AreEqual(1E-6, UnitConverter.Convert(1, Unit.SquareMeter, Unit.SquareKilometer), Delta);
    Assert.AreEqual(1E0, UnitConverter.Convert(1, Unit.SquareMeter, Unit.SquareMeter), Delta);
    Assert.AreEqual(1E2, UnitConverter.Convert(1, Unit.SquareMeter, Unit.SquareDecimeter), Delta);
    Assert.AreEqual(1E4, UnitConverter.Convert(1, Unit.SquareMeter, Unit.SquareCentimeter), Delta);
    Assert.AreEqual(1E6, UnitConverter.Convert(1, Unit.SquareMeter, Unit.SquareMillimeter), Delta);
}

```

## UnitValueTests.cs
Test dynamic conversion via UnitValue.
```C#
[Test]
public void TryConvertReturnsFalseOnIncompatibleUnits()
{
    double newValue;
    ...
    Assert.False(new UnitValue(1, Unit.SquareMeter).TryConvert(Unit.Second, out newValue));
    Assert.False(new UnitValue(1, Unit.CubicMeter).TryConvert(Unit.Second, out newValue));
}
```

## AreaTests.cs
Test conversion of area units.
The easiest is to copy the unit test for another class of units, then alter the values and names of properties and units.

As of this writing, these are the tests that should be implemented:
```
AreaUnitsRoundTrip
ArithmeticOperatorsRoundtrip
CompareToIsImplemented
CompareToThrowsOnNull
CompareToThrowsOnTypeMismatch
ComparisonOperators
EqualityOperators
EqualsIsImplemented
EqualsReturnsFalseOnNull
EqualsReturnsFalseOnTypeMismatch
SquareMetersToAreaUnits
```

## Area.cs
The easiest is to copy the struct from one of the other units and modify it.

Here are some things to keep in mind:
* Struct, not class.
* Immutable, base unit should be a readonly field.
* Inherit IComparable, IComparable<T>
* Define conversion constants near the top of the struct.
* Use #regions
* Implement unit conversion getter-properties.
* Implement static Min, Max, Zero properties if it makes sense.
* Implement static FromXXX() construction methods, similar to what TimeSpan does.
* Implement all arithmetic operators that make sense.
* Implement Equals, GetHashCode and CompareTo methods.
* Implement ToString() and use US English culture for the abbreviation or character for the unit.
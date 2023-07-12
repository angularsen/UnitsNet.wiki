This is just a dump of notes regarding the experimentation with .NET 7's Generic Math.

Today, 3 quantities (`Information, BitRate, Power`) use `decimal`, all other 120+ quantities use `double`.
With generics, the consumer would be able to choose the numeric type, including new types like `float`.

Initial implementation added in [Generic math for UnitsNet in .NET 7 by AndreasLeeb · Pull Request \#1164](https://github.com/angularsen/UnitsNet/pull/1164)

With generic math, generics might be easier to adopt. We have tried it out a little bit, but it does add quite a bit of complexity.

A few observations so far:
1. We do support generic math with new interfaces like `IArithmeticQuantity`
2. As a proof of concept we implemented `GenericMathExtensions.Sum<T>()` and `GenericMathExtensions.Average<T>`.
1. [I was not able](https://github.com/angularsen/UnitsNet/pull/1164#issuecomment-1366726144) to create a truly generic `Average()` for both `double` and `decimal`, the compiler would complain about ambiguity, so I wound up with `DecimalGenericMathExtensions.Average<T>`. It doesn't mean it can't be done, but I could not figure it out.
1. Quantities are not numbers, they are numbers + units, so we can't implement `INumber<>`, but we can implement some individual generic math interfaces like `IAdditionOperators`, `IMultiplyOperators`, `IAdditiveIdentity`.
1. Units can trip up things like `Average()` using `IAdditiveIdentity` as the starting value, which typically maps to `Length.Zero`. Since addition picks the left hand side unit, the addition argument order must be so that the accumulated value is on the right hand side, to avoid getting the base unit instead of the first item's unit.
1. Some quantities have units of different scale (Fahrenheit vs Celsius) and different zero level (Kelvin and Celsius), so you can't for example perform addition of two Temperature quantities, because 10 Celsius + 5 Celsius would in some contexts mean 15 Celsius, but it could also mean 283.15 Kelvin + 283.15 Kelvin. The operation is ambiguous. We introduced `TemperatureDelta` to make it more clear, but this is not compatible with generic math.

## Decisions and challenges
1. Can we avoid having to specify the numeric type `Length<double>` everywhere? 
  1. We could have a default `Length` and a generic `Length<T>`, where the default was like today with `double` for all or most quantities. Due to `struct` not supporting inheritance, we would have to create twice as many quantities as today.
  1. If changed from `struct` to `class`, we could create derived types in different namespaces, like `UnitsNet.Double.Length` and `UnitsNet.Decimal.Length` deriving from `Length<T>`.


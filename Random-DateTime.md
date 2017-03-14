Generates random `DateTime`.
It's accurate to 1 second.

`new RandomDateTimeGenerator(int seed)`
- new random generator with seed value

`new RandomDateTimeGenerator()`
- new random generator with default seed

`DateTime randomValue = randomDateTime.GenerateValue(minValue, maxValue);`
- date and time between min and max value where min and max is `DateTime` type

`DateTime randomValue = randomDateTime.GenerateNegativeValue();`
- random past `DateTime` 

`DateTime randomValue = randomDateTime.GeneratePositiveValue();`
- random future `DateTime`
 
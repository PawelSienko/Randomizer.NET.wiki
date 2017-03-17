Generates random `double` value. 

`new RandomDoubleGenerator()`
- new random generator with default seed

`new RandomDoubleGenerator(int seed)`
- new random generator with seed value

`double randomValue = randomDouble.GenerateValue(minValue, maxValue);`
- generates `double` between min and max value

`double randomValue = randomDouble.GenerateNegativeValue();`
- generates random negative `double` value

`double randomValue = randomDouble.GeneratePositiveValue();`
- generates random positive `double` value
Generates random `double` value. 

`new RandomDecimalGenerator()`
- new random generator with default seed

`new RandomDecimalGenerator(int seed)`
- new random generator with seed value

`decimal randomValue = randomDecimal.GenerateValue(minValue, maxValue);`
- generates `double` between min and max value

`decimal randomValue = randomDecimal.GenerateNegativeValue();`
- generates random negative `double` value

`decimal randomValue = randomDecimal.GeneratePositiveValue();`
- generates random positive `double` value
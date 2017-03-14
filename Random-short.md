Generates random `short` value.

`new RandomShortGenerator()`
- new random generator with default seed

`new RandomShortGenerator(int seed)`
- new random generator with seed value

`short randomValue = randomShort.GenerateValue(minValue, maxValue);`
- generates `short` between min and max value

`short randomValue = randomShort.GenerateNegativeValue();`
- generates random negative `short` value

`short randomValue = randomShort.GeneratePositiveValue();`
- generates random positive `short` value
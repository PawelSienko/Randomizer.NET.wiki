Generates random `long` value.

`new RandomLongGenerator()`
- new random generator with default seed

`new RandomLongGenerator(int seed)`
- new random generator with seed value

`long randomValue = randomLong.GenerateValue(minValue, maxValue);`
- random `long` value within provided range

`long randomValue = randomLong.GenerateNegativeValue();`
- random negative `long` value 

`long randomValue = randomLong.GeneratePositiveValue();`
- random positive `long` value

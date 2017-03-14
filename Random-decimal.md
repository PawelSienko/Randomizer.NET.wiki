Generates random `decimal` value.

`new RandomDecimalGenerator()`
- new random generator with default seed

`new RandomDecimalGenerator(int seed)`
- new random generator with seed value

`decimal randomValue = randomDecimal.GenerateValue(minValue, maxValue);`
- random `decimal` value between provided range

`decimal randomValue = randomDecimal.GenerateNegativeValue();`
- random negative `decimal` value 

`decimal randomValue = randomDecimal.GeneratePositiveValue();`
- random positive `decimal` value

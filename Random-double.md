Generates random double value e.g. `-5.0686352698655374E+306` <br\><br\>

`new RandomDecimalGenerator()`<br\>
- new random generator with default seed<br\><br\>

`new RandomDecimalGenerator(int seed)`<br\>
- new random generator with seed value<br\><br\>

`decimal randomValue = randomDecimal.GenerateValue(minValue, maxValue);`<br\>
- generates `double` between min and max value<br\><br\>

`decimal randomValue = randomDecimal.GenerateNegativeValue();`<br\>
- generates random negative `double` value<br\><br\>

`decimal randomValue = randomDecimal.GeneratePositiveValue();`<br\>
- generates random positive `double` value<br\><br\>
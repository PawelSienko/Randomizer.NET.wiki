Generates random float value, e.g. `-2.16226875E+38` <br\><br\>

`new RandomFloatGenerator()`<br\>
- new random generator with default seed<br\><br\>

`new RandomFloatGenerator(int seed)`<br\>
- new random generator with seed value<br\><br\>

`float randomValue = randomFloat.GenerateValue(minValue, maxValue);`<br\>
- generates random float value between min and max values<br\><br\>

`float randomValue = randomFloat.GenerateNegativeValue();`<br\>
- random negative float value<br\><br\>

`float randomValue = randomFloat.GeneratePositiveValue();`<br\>
- random positive float value<br\><br\>

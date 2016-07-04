Generates random decimal value.

`new RandomDecimalGenerator()`<br\>
- default constructor<br\>

`new RandomDecimalGenerator(int seed)`<br\>
- intial seed<br\>

`decimal randomValue = randomDecimal.GenerateValue(minValue, maxValue);`<br\>
- random decimal value within provided range<br\>

`decimal randomValue = randomDecimal.GenerateNegativeValue();`<br\>
- random negative decimal value <br\>

`decimal randomValue = randomDecimal.GeneratePositiveValue();`<br\>
- random positive decimal value<br\>

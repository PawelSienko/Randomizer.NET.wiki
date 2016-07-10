Generates random decimal value e.g. `-50344247752507714794312074293M`

`new RandomDecimalGenerator()`<br\>
- new random generator with default seed<br\><br\>

`new RandomDecimalGenerator(int seed)`<br\>
- new random generator with seed value<br\><br\>

`decimal randomValue = randomDecimal.GenerateValue(minValue, maxValue);`<br\>
- random `decimal` value between provided range<br\><br\>

`decimal randomValue = randomDecimal.GenerateNegativeValue();`<br\>
- random negative `decimal` value <br\><br\>

`decimal randomValue = randomDecimal.GeneratePositiveValue();`<br\>
- random positive `decimal` value<br\><br\>

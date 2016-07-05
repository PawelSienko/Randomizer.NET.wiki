Generates random long value e.g. `-5860841804243126272`

`new RandomLongGenerator()`<br\>
- new random generator with default seed<br\><br\>

`new RandomLongGenerator(int seed)`<br\>
- new random generator with seed value<br\><br\>

`long randomValue = randomLong.GenerateValue(minValue, maxValue);`<br\>
- random long value within provided range<br\><br\>

`long randomValue = randomLong.GenerateNegativeValue();`<br\>
- random negative long value <br\><br\>

`long randomValue = randomLong.GeneratePositiveValue();`<br\>
- random positive long value<br\><br\>

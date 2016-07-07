Generates random date and time.<br\>
**It's accurate to 1 second. So you can random date and time with 1 second difference.**<br\>

`new RandomDateTimeGenerator(int seed)`<br\>
- new random generator with seed value<br\><br\>

`new RandomDateTimeGenerator()`<br\>
- new random generator with default seed<br\><br\>

`DateTime randomValue = randomDateTime.GenerateValue(minValue, maxValue);`<br\>
- date and time between min and max value where min and max is `DateTime` type<br\><br\>

`DateTime randomValue = randomDateTime.GenerateNegativeValue();`<br\>
- random past date and time <br\><br\>

`DateTime randomValue = randomDateTime.GeneratePositiveValue();`<br\>
- random future date and time<br\>
 
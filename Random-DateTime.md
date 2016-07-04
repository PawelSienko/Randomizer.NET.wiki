Generates random date.<br\>

`new RandomDateTimeGenerator(int seed)`<br\>
- new with init seed value<br\>

`new RandomDateTimeGenerator()`<br\>
- new with default seed value<br\>

`DateTime randomValue = randomDateTime.GenerateValue(minValue, maxValue);`<br\>
- date and time between min and max value where min and max is `DateTime` type<br\>

`DateTime randomValue = randomDateTime.GenerateNegativeValue();`<br\>
- random past date and time <br\>

`DateTime randomValue = randomDateTime.GeneratePositiveValue();`<br\>
- random future date and time<br\>
 
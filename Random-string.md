Generates random `string` with alphanumeric chars `[a-Z] or [0-9]`.

`new RandomAlphanumericStringGenerator()` <br\>
- new random generator with default seed<br\>

`new RandomAlphanumericStringGenerator(int seed)`<br\>
- new random generator with seed value<br\><br\>

`string randomValue = randomAlphanumericString.GenerateValue();` <br\>
- random `string` with 25 characters.

`string randomValue = randomAlphanumericString.GenerateValue(100);`<br\>
- random `string` with 100 characters

`string randomValue = randomAlphanumericString.GenerateLowerCaseValue(100);`<br\>
- random lowercase `string` with 100 character

`string randomValue = randomAlphanumericString.GenerateValueWithout(25,'f','Z','1');`<br\>
- random string with excluded characters e.g. 'f','Z','1'.
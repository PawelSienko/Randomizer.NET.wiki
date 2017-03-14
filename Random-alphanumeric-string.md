Generates random `string` with alphanumeric chars `[a-Z] or [0-9]`.

`new RandomAlphanumericStringGenerator()` 
- new random generator with default seed<br\>

`new RandomAlphanumericStringGenerator(int seed)`
- new random generator with seed value<br\><br\>

`string randomValue = randomAlphanumericString.GenerateValue();`
- random `string` with 25 characters.

`string randomValue = randomAlphanumericString.GenerateValue(100);`
- random `string` with 100 characters

`string randomValue = randomAlphanumericString.GenerateLowerCaseValue(100);`
- random lowercase `string` with 100 character

`string randomValue = randomAlphanumericString.GenerateValueWithout(25,'f','Z','1');`
- random string with excluded characters e.g. 'f','Z','1'.
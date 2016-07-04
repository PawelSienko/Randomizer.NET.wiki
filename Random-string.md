Generates chars `[a-Z] or [0-9]` e.g. `aSw3d1`

`new RandomAlphanumericStringGenerator()` <br\>
- parameterless constructor <br\>

`new RandomAlphanumericStringGenerator(int seed)`<br\>
- with seed value <br\>

`string randomValue = randomAlphanumericString.GenerateValue();` <br\>
- random string with 25 characters.

`string randomValue = randomAlphanumericString.GenerateValue(100);`<br\>
- random string with 100 characters

`string randomValue = randomAlphanumericString.GenerateLowerCaseValue(100);`<br\>
- random lowercase string with 100 character

`string randomValue = randomAlphanumericString.GenerateUpperCaseValue(100);`<br\>
- random uppercase string with 100 characters
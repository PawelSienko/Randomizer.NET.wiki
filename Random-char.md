Generates random alphanumeric `char`
It's generated from array `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789`
e.g
If you put range between `c` and `F` **it will throw an exception.**

`new RandomAlphanumericCharGenerator()`
- new random generator with default seed

`new RandomAlphanumericCharGenerator(int seed)`
- new random generator with seed value

`char randomValue = randomCharacter.GenerateValue('c', '1');`
- generates random `char` between `c` and `1`

`char randomValue = randomCharacter.GenerateValue();``
- generates random `char` from `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789` array
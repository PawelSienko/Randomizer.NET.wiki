Generates random alphanumeric char e.g `s`,`C`,`1`<br\>
It's generated from array `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789`<br\>
e.g
If you put range between `c` and `F` **it will throw an exception.**<br\><br\>

`new RandomAlphanumericCharGenerator()`<br\>
- new random generator with default seed<br\><br\>

`new RandomAlphanumericCharGenerator(int seed)`<br\>
- new random generator with seed value<br\><br\>

`char randomValue = randomCharacter.GenerateValue('c', '1');`<br\>
- generates random `char` between `c` and `1`<br\><br\>

`char randomValue = randomCharacter.GenerateValue();``<br\>
- generates random `char` from `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789` array
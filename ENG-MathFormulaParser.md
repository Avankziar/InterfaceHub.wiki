The [MathFormulaParser](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/math/MathFormulaParser.java) interface deals with the interpretation or parsing of mathematical formulas.

# The formula
The MathFormulaParser enables several things, including the mathematical operations:
* `+` addition
* `-` subtraction 
* `*` multiplication 
* `/` division 
* `^` Exponent 
* `%` Modulo 

Possible functions are
* `abs` Absolute value 
* `ceil` Next higher integer 
* `floor` Next lower integer 
* `round` Next integer 
* `ln` Natural Logarythm (base e) 
* `log` Decadic logarithm 
* `average` Average of the arguments 
* `sum` Sum of the arguments 
* `max` Maximum of arguments 
* `min` minimum of the arguments 
* `random` Random decimal number (between 0 & 1) 
* `sin` Sine 
* `cos` Cosine 
* `tan` tangent 
* `asin` Arc Sine 
* `acos` Arc Cosine 
* `atan` arc tangent 
* `sinh` Hyperbolic sine 
* `cosh` Hyperbolic cosine 
* `tanh` hyperbolic tangent

And finally the possible constants:
* `pi` [circle number Pi](https://en.wikipedia.org/wiki/Pi) (3.14159...)
* `phi` [Golden Ratio](https://en.wikipedia.org/wiki/Golden_ratio) (1.61803398874989484820)
* `e` [Euler's number](https://en.wikipedia.org/wiki/E_(mathematical_constant)) (2.718281...)
* `gamma` [Euler-Mascheroni constant](https://en.wikipedia.org/wiki/Euler%27s_constant) (0.57721566490153286060)
* `rzetaIII` [Apéry constant](https://en.wikipedia.org/wiki/Ap%C3%A9ry%27s_constant) (1.20205690315959428539)
* `eb` [Erdos-Borwein constant](https://en.wikipedia.org/wiki/Erd%C5%91s%E2%80%93Borwein_constant) (1.60669515241529176378)
* `µ` [Ramanujan-Soldner constant](https://en.wikipedia.org/wiki/Ramanujan%E2%80%93Soldner_constant) (1.45136923488338105028396848589202744949303228364801)
* `varpi` [Lemniskatische Constant](https://en.wikipedia.org/wiki/Lemniscate_constant) (2.62205755429211981046483958989111941368275495143162)

# For users
In order to write formulas in config files, a complete variation of the above-mentioned operation, functions and constants is now possible, as well as integers (5 or 1889), decimal numbers (8.55 or 0.999684) and parentheses.<br>
Please note that for a decimal number the separator is a period `.`. As well as using brackets for functions.

Some formulas of some plugins allow additional non-native replacers.<br>
This could be, for example, the number of online players, or the money in the account, etc. But something like this should also be mentioned separately by the plugin creator.

# For developers
To interpret mathematical formulas, this formula is required as a _String_.<br>
Example:
```
String formula = "100*pi*group_amount";
//The 100 is a number and the pi is a native replacer.
```

All non-native replacers must be supplied via HashMap<String,Double>.
Example:
```
String formula = "100*pi*group_amount";
//The group_amount is not a native replacer.
HashMap<String,Double> map = new HashMap<>();
map.put("group_amount", 9.0);
```

Finally it needs to be parsed:
```
String formula = "100*pi*group_amount";
HashMap<String,Double> map = new HashMap<>();
map.put("group_amount", 9.0);
double d = MathFormulaParser.parse(formula, map);
```
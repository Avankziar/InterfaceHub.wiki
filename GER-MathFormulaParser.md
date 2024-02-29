Das Interface [MathFormulaParser](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/math/MathFormulaParser.java) handelt von der Interpretation oder Parsing von mathematischen Formeln.

# Die Formel
Der MathFormulaParser ermöglich einiges, darunter fallen die mathematischen Operation:
* `+` Addition
* `-` Subtraktion 
* `*` Multiplikation 
* `/` Division 
* `^` Exponente 
* `%` Modulo 

Mögliche Funktionen sind:
* `abs` Absoluter Wert 
* `ceil` Nächst höhere Ganzzahl 
* `floor` Nächst tiefere Ganzzahl 
* `round` Nächste Ganzzahl 
* `ln` Natürlicher Logarythmus (Basis e) 
* `log` Dekadischer Logarythmus 
* `average` Durchschnitt der Argumente 
* `sum` Summe der Argument 
* `max` Maximum der Argumente 
* `min` Minimum der Argumente 
* `random` Random Dezimalzahl (Zwischen 0 & 1) 
* `sin` Sinus 
* `cos` Cosinus 
* `tan` Tangente 
* `asin` Arc Sinus 
* `acos` Arc Cosinus 
* `atan` Arc Tangente 
* `sinh` Hyperbel Sinus 
* `cosh` Hyperbel Cosinus 
* `tanh` Hyperbel Tangente 

Und zuletzt die möglichen Konstanten:
* `pi` [Kreiszahl Pi](https://de.wikipedia.org/wiki/Kreiszahl) (3.14159...)
* `phi` [Goldener Schnitt](https://de.wikipedia.org/wiki/Goldener_Schnitt) (1.61803398874989484820)
* `e` [Eulersche Zahl](https://de.wikipedia.org/wiki/Eulersche_Zahl) (2.718281...)
* `gamma` [Euler-Mascheroni-Konstante](https://de.wikipedia.org/wiki/Euler-Mascheroni-Konstante) (0.57721566490153286060)
* `rzetaIII` [Apéry-Konstante](https://de.wikipedia.org/wiki/Ap%C3%A9ry-Konstante) (1.20205690315959428539)
* `eb` [Erdős-Borwein-Konstante](https://de.wikipedia.org/wiki/Erd%C5%91s-Borwein-Konstante) (1.60669515241529176378)
* `µ` [Ramanujan-Soldner-Konstante](https://de.wikipedia.org/wiki/Ramanujan-Soldner-Konstante) (1.45136923488338105028396848589202744949303228364801)
* `varpi` [Lemniskatische Konstante](https://de.wikipedia.org/wiki/Lemniskatische_Konstante) (2.62205755429211981046483958989111941368275495143162)

# Für Anwender
Um nun Formel in Config Datein zu schreiben, so ist nun eine Komplette Variation der Oben genannten Operation, Funktionen und Konstanten möglich, sowie Ganzzahlen (5 oder 1889), Dezimalzahlen (8.55 oder 0.999684) und Klammern.<br>
Zu beachten, dass bei einer Dezimalzahl das Trennzeichen ein Punkt `.` ist. Sowie bei Funktionen Klammer zu nutzen.

Manche Formeln mancher Pluging erlauben zusätzliche nicht native Replacer.<br>
Dass können beispielsweise die Onlinespieleranzahl sein, oder das Geld auf dem Konto etc. So etwas sollte aber vom Pluginersteller auch extra erwähnt sein.

# Für Entwickler
Um Mathematische Formeln zu interpretieren, wird diese Formel als _String_ benötig.<br>
Beispiel:
```
String formula = "100*pi*group_amount";
//Die 100 ist eine Zahl und das pi ist ein nativer Replacer.
```

Alle nicht nativen Replacer müssen per HashMap<String,Double> mitgeliefert werden.
Beispiel:
```
String formula = "100*pi*group_amount";
//Der group_amount ist kein nativer Replacer.
HashMap<String,Double> map = new HashMap<>();
map.put("group_amount", 9.0);
```

Zuletzt muss es geparst werden:
```
String formula = "100*pi*group_amount";
HashMap<String,Double> map = new HashMap<>();
map.put("group_amount", 9.0);
double d = MathFormulaParser.parse(formula, map);
```
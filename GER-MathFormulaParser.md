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
* Absoluter Wert `abs`
* Nächst höhere Ganzzahl `ceil`
* Nächst tiefere Ganzzahl `floor`
* Nächste Ganzzahl `round`
* Natürlicher Logarythmus (Basis e) `ln`
* Dekadischer Logarythmus `log`
* Durchschnitt der Argumente `average`
* Summe der Argument `sum`
* Maximum der Argumente `max`
* Minimum der Argumente `min`
* Random Dezimalzahl (Zwischen 0 & 1) `random`
* Sinus `sin`
* Cosinus `cos`
* Tangente `tan`
* Arc Sinus `asin`
* Arc Cosinus `acos`
* Arc Tangente `atan`
* Hyperbel Sinus `sinh`
* Hyperbel Cosinus `cosh`
* Hyperbel Tangente `tanh`


# Für Anwender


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
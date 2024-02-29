Das Interface [MathFormulaParser](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/math/MathFormulaParser.java) handelt von der Interpretation oder Parsing von mathematischen Formeln.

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
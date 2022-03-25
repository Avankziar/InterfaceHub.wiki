Das Wirtschaftsystem in IFH (folgend IFHE, InterfaceHub Economy) ist etwas komplexer als das in Vault, weshalb es erklärt werden sollte:
* Der erste große Unterschied von IFHE ist, dass es auch Spigot sowie auf Bungeecord benutzt werden kann. Dies sorgt für den offensichtlichen Vorteil, BungeeCord Plugins auch direkt auf eine Wirtschaftsanbindung zugreifen zu können. Mehr dazu [[hier|GER-Interface-Integration]].
* Vault nutzt OfflinePlayer als Spielerreferenz, was als veraltet gilt. IFHE nutzt die UUIDs.
* IFHE hat keine "Spielergebundenen" Accounts. Jeder Spieler ist theoretisch in der Lage eine unendliche Anzahl an accounts zu besitzen. Auch muss der Eigentümer eines Accounts kein Spieler sein. Der Server (oder die Plugins) sowie NPCs können Eigentümer werden. Für diesen Umstand kan IFH durch den Provider eine UUID generieren.
* Jeder Account in IFHE hat folgende Eigenschaften: ID, Name, Eigentümer, Kontostand, Type, Kategorie, Währung und ob dieser Vordefiniert wurde. Während die ersten vier selbstverständlich sind, bedeutet Type das hier zwischen einer Briftasche(Wallet) und einem Bankkonto unterschieden wird. Die Kategorie setzt eine grobe Handlungsrichtung aus, dies ist vor allem für den Defaultaccount und externe Bearbeitung nützlich. Die Währung mag logisch sein, im Endeffekt bedeutet das nur, dass jeder Account an eine Währung gebunden ist. Die Vordefinierung ist ein Wahrheitswert um zu ermitteln, ob der Account vom Spieler(false) oder vom eigentlichen Economy Provider(true) erstellt wurde.
* IFHE setzt auf für externe Anfragen zusätzlich auf ein DefaultAccountsystem. Bedeutet, durch die Account Kategorie können externe Plugins auf genau das Konto zugreifen, falls vorhanden, deren Kategorie sie entsprechen. Bspw. Ein Shops Plugin hätte dadurch die Möglichkeit auf ein Account des Spielers zurückzugreifen, welcher von der Kategorie Shop ist. **Falls eine entsprechende Account Kategorie fehlt, lässt sich diese nachreichen. PM an Avankziar**
* Das Account Management ist auch ein großer Unterschied zu Vault. Es erlaubt ein Halbdynamischen Rechtesystem für andere Spieler, um mit dem eigenen Konto zu interagieren. Das gilt auch für den Eigentümer. Bedeutet, durch dieses System können auch Steueraccounts erstellt werden, wo alle Steuern und Abgaben eines Spielers landen, wo der Eigentümer aber nur Einsichtrechte hat, kein Abheberechte.
* Das Währungssystem von IFHE unterscheidet sich ebenfalls stark von Vault. Es setzt auf eine bessere Definierung der Währung an sich. Den wo Vault nur den Major (bspw. Dollar) und den Minor(bspw. Cent) erlauben, erlaubt IFHE auch noch ein Symbol, sowie noch mehr Abstufungen. Das erlaubt Währung wie bspw. *Gold, Silber und Kupfer* oder noch mehr Abstufungen. Natürlich wird pro Abstufung definiert, wie diese zur Grundabstufung (bspw. Cent oder Kupfer) steht. Gleichzeitig definiert es noch einen Vergleichswert. Dieser ist für das Umtausch zwischen den Währungen von Belang um zu definieren, wie viel Wert Währung A zu B hat.
* Die Handhabung einer Transaktion ist in den 2 von 3 Grundformen Vault ähnlich. Dort wird auch mit einer Abhebungs- und einer Einzahlmethode gearbeitet. Was IFHE anders macht, liegt zuerst an der 3 Form, der Transaktion zwischen 2 Accounts. Diese sorgt für eine direkte Umsetztung des Geldes. Zu diesen Grundformen gesellen sich aber noch ihre Weiterführungen. Diese Erlauben entweder die Angabe von Steuern mit einem seperaten Steueraccount, die Angabe von einer Transaktionskategorie sowie einen Satz zur Beschreibung oder alles zusammen. Kurz Steuern und Transaktionhistorie in einer Methode.
* Die letztendliche Ausgabe ist ebenfalls viel besser definierbar. Während bei Vault nur der Wert angegeben werden kann, so ist bei IFHE, wenn man möchte, noch die eigentliche genutze Währung, die Wertgenauigkeit für Dezimalzahlen, welche der Abstufungen man nutzen möchte, ob man SIPrefixe nutzen möchte, ob man anstelle des Namens das Symbol nutzen möchte, sowie der Tausend- und der Dezimalseperator. Für Beispiele siehe [hier](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/Economy.java).

# How to Use Economy
Wir gehen von de Fall aus, dass man die Economy als Verbraucher anwenden möchten.<br>
**Man beachte, dass alle Funktionen natürlich von einem Object kommen, welches das Interface implementiert hat.** Wie man das anstellt kann man [[hier|GER-Interface-Integration#Provider-Spigot]] nachvollziehen

# AccountHandling
## Wie bekomme ich einen Account?
Um einen Account als Objekt zu erhalten gibt es verschiedene Möglichkeiten die alle in dem [AccountHandling](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/subinterfaces/AccountHandling.java) Interface hinterlegt sind.
Hier zuerst die Anfrage ob der Account existiert. Da hat man folgende Möglichkeiten:
```
boolean existAccount(UUID uuid, String accountName);
	
boolean existAccount(UUID uuid, String accountName, EconomyCurrency accountCurrency);
	
boolean existAccount(UUID uuid, EconomyCurrency accountCurrency, AccountType accountType, AccountCategory accountCategory,
		EconomyEntity.EconomyType entityType);
	
boolean existAccount(UUID uuid, String accountName, EconomyCurrency accountCurrency, AccountType accountType, AccountCategory accountCategory,
		EconomyEntity.EconomyType entityType);
```
Alle Methoden erlauben eine UUID als Abfrage. Sollte der Name des Account nicht bekannt sein, kann man mit den letzten beiden diese durch die anderen Parameter ergänzen.

Folgende Methoden erlauben einen Account zu holen:
```
Account getAccount(int id);
	
Account getAccount(EconomyEntity owner, String accountName);
	
Account getAccount(UUID ownerUUID, String accountName, EconomyEntity.EconomyType ownerEntityType, AccountType accountType, 
         AccountCategory accountCategory,EconomyCurrency accountCurrency);
	
Account getAccount(EconomyEntity owner, String accountName, AccountType accountType, AccountCategory accountCategory, EconomyCurrency accountCurrency);
```

Es ist anzumerken, dass diese direkte Anwahl eines Accountes nur dafür bestimmt sein sollen, wenn exakt alle Parameter bekannt sind. Für den Fall, dass man nur einen Account aus einer bestimmten Kategorie etc. haben möchte, so nutzt man die Methoden des Defaultaccounts, welche wie folgt sind:

```
Account getDefaultAccount(UUID ownerUUID);

Account getDefaultAccount(UUID ownerUUID, AccountCategory accountCategory);
	
Account getDefaultAccount(UUID ownerUUID, AccountCategory accountCategory, EconomyCurrency currency);
```
Es ist anzumerken, dass falls Kategorie und/oder Währungsparameter fehlen, die AccountCategory.MAIN und die Defaultwährung mit CurrencyType.DIGITAL benutzt werden.<br>
**Diese DefaultAccount sind der primäre Zugang für externe Plugins, bzw. Economy Verbraucher Plugins.**

Um abzufragen **ob** ein Spieler zu einem Account Zugriff hat, auch wenn es sein eigener ist, so kann man de Managemethode nutzen.
```
boolean canManageAccount(Account account, UUID uuid, AccountManagementType accountManagementType);
	
boolean canManageAccount(int accountID, UUID uuid, AccountManagementType accountManagementType);
```

Zuletzt fehlen noch die Entity-, createAccount-, deleteAccount- und Accountsmethoden, welche aber relativ selbsterklärend sind.

# CurrencyHandling
## Wie erhalte ich eine Währung?
Währungen werden im [CurrencyHandler](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/subinterfaces/CurrencyHandling.java) behandelt.<br>
Währungen können wie Accounts abgefragt werden ob sie überhaupt existieren. Dazu folgende Methode:
```
boolean existsCurrency(String uniqueCurrencyName);

EconomyCurrency getCurrency(String uniqueName);
```
Bedeutet, falls man wissen will ob eine *spezielle* Währung existiert oder besser gesagt, geladen ist, so ist diese Methode sinnvoll.

Aber falls man auf die Defaultmethoden bzw. alle geladenen Methoden zugreifen möchte, so kann man dies hiermit erreichen:
```
EconomyCurrency getDefaultCurrency(CurrencyType type);

ArrayList<EconomyCurrency> getCurrencies(CurrencyType type);

ArrayList<EconomyCurrency> getExchangableCurrencies(CurrencyType type);
```
Anmerkung zum letzten Methode, dies listet alle Währungen auf, welche umtauschbar sind.<br>
Zum Umtausch von Währungen wurde extra eine vordefinierte Umtauschmethode von IFH zur Verfügung gestellt. Diese rechnet ein Exchange-Objekt aus, welches genau ausgibt, wielviel Geld von Währung A zu entfernen ist und wieviel zu B hinzuzugeben ist, dazu mit Transaktionsteuern, wenn man das denn will.
```
default Exchange getExchangeOfCurrency(double amountFromCurrency, EconomyCurrency fromCurrency, EconomyCurrency toCurrency,
			double taxInPercent, boolean taxAreExclusive, boolean taxationBeforeExchange)
```
Dabei ist der `boolean taxationBeforeExchange` von großer Bedeutung, er legt fest, auf welcher der Währungen Steuern bezahlt werden. Dieser *Exchange* wird vorallem bei einer Methode im TransactionHandling wichtig.

## Wie erstelle ich eine eigene Währung?
Oft gehen Plugins mit selbstdefinierter Währung einher, um dies in IFH zu ermöglichen, sind spezielle Methoden und folgender Ablauf bei jedem Serverstart von Nöten. **Achtung!** Regestriert die Währung aber erst dann, wenn der EconomyProvider geladen ist. D.h. mit ein paar Sekunden Verzögerung.
```
//return registerCurrency(currency, 0, false, 0, false, ",", ".", new LinkedHashMap<>()); As default
boolean registerCurrency(Currency currency);
	
boolean registerCurrency(Currency currency, int gradationQuantity, boolean useSIPrefix, int decimalPlaces, boolean useSymbol,
			String thousandSeperator, String decimalSeperator, LinkedHashMap<Double, String> siPrefix);
```
Die erste Methode ist ein Shortcut für alle, die keine speziellen Eigenschaften für die Formatausgabe haben.<br>
Nun folgt der Ablauf:
```
//Hier werden die Abstufungen eingerichtet. Hier als Beispiel für Gold, Silber und Kupfer
// 1 Gold = 100 Silber = 10000 Kupfer

ArrayList<Gradation> gr = new ArrayList<>();
gr.add(new Gradation("Silber"), "Silber"), "Ag"), 100));
gr.add(new Gradation("Gold"), "Gold"), "Au"), 10000));

CurrencyGradation cg = new CurrencyGradation(new Gradation("Kupfer", "Kupfer", "Cu", 0), gr.toArray(new Gradation[0]));

Currency cu = new Currency() //Erstellung einer neuen Währung
		.setUnique(uniquename) //Einzigartiger Name
		.setStandartUnitWorth(1.0) //Umtauschwert für andere Währungen. Standart ist 1.0 (Theoretisch nicht benötigt)
		.setExchangeable(false) //true falls die Währung umtauschbar sein soll. (Theoretisch nicht benötigt)
		.setTaxationBeforeExchange(false) //Ob bei einer Transaktion von dieser Währung zu einer anderen, diese besteurt sein soll (Theoretisch nicht benötigt)
		.setCurrencyType(CurrencyType.DIGITAL)) //Der Währungstyp. Zu beachten ist, das momentan nur DIGITAL unterstütz wird.
		.setCurrencyGradation(cg); //Einsetzung der Abstufungen

//Entweder nun die erste Registrierungsmethode anwenden oder die zweite. Hier mal die zweite.
//Es werden noch 2 SIPrefixe eingebaut, für die k = 1000 und 

LinkedHashMap<Double, String> map = new LinkedHashMap<>();
map.put(SIPrefix.KILO.getDecimal(), "k")
map.put(SIPrefix.MEGA.getDecimal(), " Mio."));

registerCurrency(cu, 2, true, 2, false, ".", ",", map);
```
Fertig ist eure Registrierung. Und wie schon gesagt, dieser Vorgang muss bei jedem Serverstart wiederholt werden um die Währung zu "laden".<br>
Falls ihr nun eure spezifische Währung holen möchtet, könnt Ihr das so wie folgt lösen:
```
EconomyCurrency yourcurrency = getCurrency("YourCurrencyName");
```

# TransactionHandling
Das [TransactionHandling](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/subinterfaces/TransactionHandling.java) ist der Ort, wo die eigentlichen Geschäfte ablaufen.<br>
Wie bei Vault gibt es das `withdraw` und das `deposit`. Neu dazu gekommen und vorzügig zu nutzen bei einer Transaktion zwischen 2 Accounts ist das `transaction`.<br>
Bei jeder Aktion dieser Drei, wird immer ein Account und den Betrag vermerkt. Bei der Transaktion wird natürlicherweise noch der Account mitangebeben, wohin das Geld geht.<br>
Nun hat man durch IFH aber noch folgende Möglichkeiten, die auch kombinierbar sind:
* Eine Transaktionskategorie sowie ein Transaktionskommentar anhängen. Dies wird als späterer Transaktionshistorie sichtbar.
* Steuern. Dabei wird die Steuer in Prozent (1.0 für 1% etc.) angegeben. Der `boolean taxAreExclusive` bestimmt, ob auf den Betrag noch die Steuer gerechnet werden (Exklusiv) oder ob es im Betrag enthalten ist (Inklusiv). Der "steuerpflichtige" Teil des Betrages kann dann, wenn vorhanden, auf einen Steueraccount des `withdraw` Accounteigentümers eingezahlt werden.

Somit sieht die vollständige Methode wie folgt aus:
```
EconomyAction transaction(Account withdraw, Account deposit, double amount, double taxInPercent, boolean taxAreExclusive, Account taxDepot,
			OrdererType type, String ordererUUIDOrPluginName, String actionLogCategory, String actionLogComment);
```
Als letztens in der Methode verbleibt noch der `OrdererType` und der `String ordererUUIDOrPluginName`. Simpel erklärt handelt es sich um den Initiator oder Auftraggeber der Transaktion. Dort verbleiben 2 Möglichkeiten:
* `OrdererType.PLAYER`, damit ist ein Spieler gemeint, somit sollte im folgenden String eine UUID angegeben werden.
* `OrdererType.PLUGIN`, damit ist ein Plugin oder ähnliches gemeint. Bspw. hat ein Guildenplugin die Transaktion wegen eines Guildenbeitrags aufgegeben.

# FormatOutput
Mit dem FormatOutput, also der Ausgabe, ist die letztendliche Chatausgabe oder ähnliches gemeint. Anderes wie bei Vault ist ziemlich viel machbar. Die Methoden sind in der [Economy.class](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/Economy.java) zu finden.
```
String format(double amount, @Nonnull EconomyCurrency economyCurrency);

String format(double amount, @Nonnull EconomyCurrency economyCurrency, int gradationQuantity, int decimalPlaces, 
			boolean useSIPrefix, boolean useSymbol);

String format(double amount, @Nonnull EconomyCurrency economyCurrency, int gradationQuantity, int decimalPlaces, 
			boolean useSIPrefix, boolean useSymbol, String thousandSeperator, String decimalSeperator);
```
Bei den Methoden ist die Ersten zu nutzen, wenn alle weitern Wert dem Standart überlassen werden.<br>
Die zwei weitern Methoden erlauben dageben eine sehr genau Definierung der Ausgabe. Im folgenden sind Beispiele der Ausgabe mit den Werten zu sehen:
```
1 Dollar = 100 Cents
1 Gold = 100 Silver = 10.000 Copper
thousandSeperator = Seperation between Thousand (here ,)
decimalSeperator = Decimalseperator (here .)
k = kilo(thousand), M = Mega(Million), G = Giga(Billion) ... [should be configurable]
gQ = gradationQuantity | SI = useSIPrefix | dP = decimalPlaces | uS = useSymbol
F.e.: 
* <br><b>1,820 $</b>                      (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>true</b>)
* <br><b>1,820.1 $</b>                    (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>1</b> | uS: <b>true</b>)
* <br><b>1,820 $ 10 ¢</b>                 (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>1</b> | uS: <b>true</b>)
* <br><b>1,8201 ¢</b>                     (gQ:<b>-1</b> | SI: <b>false</b> | dP: <b>1</b> | uS: <b>true</b>)
* <br><b>1,820 $ 10.0 ¢</b>               (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>1</b> | uS: <b>true</b>)
* <br><b>1,820 Dollars</b>                (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>false</b>)
* <br><b>1,820.1 Dollars</b>              (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>1</b> | uS: <b>false</b>)
* <br><b>1,820 Dollars 10 Cents</b>       (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>false</b>)
* <br><b>1,820 Dollars 10.0 Cents</b>     (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>1</b> | uS: <b>false</b>)
* <br><b>1.8k Dollars</b>                 (gQ: <b>1</b> | SI: <b>true</b>  | dP: <b>1</b> | uS: <b>false</b>)
* <br> => Now for rpg like currency
* <br><b>211 Au</b>                       (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>true</b>)
* <br><b>211.13 Au</b>                    (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>2</b> | uS: <b>true</b>)
* <br><b>211 Au 13 Ag</b>                 (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>true</b>)
* <br><b>211 Au 13 Ag 88 Cu</b>           (gQ: <b>2</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>true</b>)
* <br><b>211 Au 13 Ag 88.0 Cu</b>         (gQ: <b>2</b> | SI: <b>false</b> | dP: <b>1</b> | uS: <b>true</b>)
* <br><b>211 Gold</b>                     (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>false</b>)
* <br><b>211 Gold 13 Silver</b>           (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>false</b>)
* <br><b>211 Gold 13 Silver 88 Copper</b> (gQ: <b>2</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>false</b>)
* <br><b>21,113 Silver 88 Copper</b>      (gQ:<b>-1</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>false</b>)
* <br><b>2,111,388 Copper</b>             (gQ:<b>-2</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>false</b>)
* <br><b>2,111,388.0 Copper</b>           (gQ:<b>-2</b> | SI: <b>false</b> | dP: <b>1</b> | uS: <b>false</b>)
* <br><b>2.1M Copper</b>                  (gQ:<b>-2</b> | SI: <b>true</b>  | dP: <b>1</b> | uS: <b>false</b>)
```
The economy system in IFH (hereafter IFHE, InterfaceHub Economy) is a bit more complex than the one in Vault, so it should be explained:
* The first major difference of IFHE is that it can also be used Spigot as well as on Bungeecord. This provides the obvious advantage of allowing BungeeCord plugins to also directly access an economy connection. More about this [[here|GER interface integration]].
* Vault uses OfflinePlayer as a player reference, which is considered deprecated. IFHE uses UUIDs.
* IFHE does not have "player bound" accounts. Each player is theoretically able to own an infinite number of accounts. Also, the owner of an account does not have to be a player. The server (or plugins) as well as NPCs can become owners. For this circumstance IFH can generate a UUID by the provider.
* Each account in IFHE has the following properties: ID, Name, Owner, Account Balance, Type, Category, Currency and whether it has been predefined. While the first four are self-evident, Type means that a distinction is made between a wallet and a bank account. The category sets a rough direction of action, this is especially useful for the default account and external editing. The currency may be logical, in the end it just means that each account is bound to a currency. The default is a truth value to determine if the account was created by the player(false) or the actual economy provider(true).
* IFHE relies on for external requests additionally on a DefaultAccountsystem. Means, by the account category external plugins can access exactly the account, if available, whose category they correspond to. For example a Shops plugin would have the possibility to access an account of the player, which is of the category Shop. **If a corresponding account category is missing, it can be submitted later. PM to Avankziar**
* The account management is also a big difference to Vault. It allows a semi-dynamic permissions system for other players to interact with your account. This also applies to the owner. Means, through this system also tax accounts can be created, where all taxes and fees of a player end up, but where the owner only has viewing rights, no withdrawal rights.
* The IFHE currency system is also very different from Vault. It relies on a better definition of the currency itself. Where Vault only allows the major (e.g. dollar) and minor (e.g. cent), IFHE also allows a symbol, as well as more gradations. This allows currency such as *gold, silver and copper* or even more gradations. Of course it is defined per gradation, how this stands to the basic gradation (e.g. cent or copper). At the same time it defines a comparison value. This is relevant for the exchange between the currencies to define how much value currency A has to currency B.
* The handling of a transaction is similar in the 2 of 3 basic forms Vault. There it also works with a withdrawal and a deposit method. What makes IFHE different is first of all the 3 form, the transaction between 2 accounts. This ensures a direct conversion of the money. However, these basic forms are joined by their continuations. These allow either the specification of taxes with a separate tax account, the specification of a transaction category as well as a sentence for the description or all together. In short taxes and transaction history in one method.
* The final output is also much more definable. While with Vault only the value can be specified, with IFHE, if you want, you can still specify the actual currency used, the value precision for decimal numbers, which of the gradations you want to use, whether you want to use SIPrefixes, whether you want to use the symbol instead of the name, as well as the thousand and the decimal separator. For examples see [here](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/Economy.java).

# How to Use Economy
We assume that you want to use the economy as a consumer.<br>
**Note that all functions of course come from an object that has implemented the interface.** You can see how to do this [[here|GER-Interface-Integration#Provider-Spigot]].

# AccountHandling
## How do I get an account?
There are several ways to get an account as an object, all of which are in the [AccountHandling](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy /subinterfaces/AccountHandling.java) interface are stored.
Here first the query whether the account exists. You have the following options:
```
boolean existAccount(UUID uuid, String accountName);

boolean existAccount(UUID uuid, String accountName, EconomyCurrency accountCurrency);

boolean existAccount(UUID uuid, EconomyCurrency accountCurrency, AccountType accountType, AccountCategory accountCategory,
EconomyEntity.EconomyType entityType);

boolean existAccount(UUID uuid, String accountName, EconomyCurrency accountCurrency, AccountType accountType, AccountCategory accountCategory,
EconomyEntity.EconomyType entityType);
```
All methods allow a UUID as query. If the name of the account is not known, you can add the other parameters to the last two.

The following methods allow to get an account:
```
Account getAccount(int id);

Account getAccount(EconomyEntity owner, String accountName);

Account getAccount(UUID ownerUUID, String accountName, EconomyEntity.EconomyType ownerEntityType, AccountType accountType,
         AccountCategory accountCategory,EconomyCurrency accountCurrency);

Account getAccount(EconomyEntity owner, String accountName, AccountType accountType, AccountCategory accountCategory, EconomyCurrency accountCurrency);
```

It should be noted that this direct selection of an account should only be intended if exactly all parameters are known. In the event that you only want to have one account from a certain category etc., you use the methods of the default account, which are as follows:

```
Account getDefaultAccount(UUID ownerUUID);

Account getDefaultAccount(UUID ownerUUID, AccountCategory accountCategory);

Account getDefaultAccount(UUID ownerUUID, AccountCategory accountCategory, EconomyCurrency currency);
```
It should be noted that if category and/or currency parameters are missing, the AccountCategory.MAIN and the default currency with CurrencyType.DIGITAL are used.<br>
**These default accounts are the primary access for external plugins or economy consumer plugins.**

To query **whether** a player has access to an account, even if it's his own, you can use the manage method.
```
boolean canManageAccount(Account account, UUID uuid, AccountManagementType accountManagementType);

boolean canManageAccount(int accountID, UUID uuid, AccountManagementType accountManagementType);
```

Finally, the Entity, createAccount, deleteAccount and Account methods are still missing, but they are relatively self-explanatory.

# Currency Handling
## How do I get currency?
Currencies are handled in the [CurrencyHandler](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/subinterfaces/CurrencyHandling.java).<br>
Currencies, like accounts, can be queried as to whether they even exist. The following method for this:
```
boolean existsCurrency(String uniqueCurrencyName);

EconomyCurrency getCurrency(String uniqueName);
```
Means, if you want to know if a *special* currency exists or rather is loaded, this method makes sense.

But if you want to access the default methods or all loaded methods, you can do this with:
```
EconomyCurrency getDefaultCurrency(CurrencyType type);

ArrayList<EconomyCurrency> getCurrencies(CurrencyType type);

ArrayList<EconomyCurrency> getExchangableCurrencies(CurrencyType type);
```
Note on the last method, this lists all currencies that are exchangeable.<br>
A predefined exchange method was provided by IFH for exchanging currencies. This calculates an exchange object, which outputs exactly how much money to remove from currency A and how much to add to B, plus transaction taxes if you want that.
```
default Exchange getExchangeOfCurrency(double amountFromCurrency, EconomyCurrency fromCurrency, EconomyCurrency toCurrency,
double taxInPercent, boolean taxAreExclusive, boolean taxationBeforeExchange)
```
The `boolean taxationBeforeExchange` is of great importance, it determines on which of the currencies taxes are paid. This *Exchange* is especially important for a method in TransactionHandling.

## How do I create my own currency?
Plugins often come with a self-defined currency to do this iTo enable IFH, special methods and the following procedure are required for every server start. **Caution!** Registers the currency only when the EconomyProvider is loaded. I.e. with a few seconds delay.
```
//return registerCurrency(currency, 0, false, 0, false, ",", ".", new LinkedHashMap<>()); As default
boolean registerCurrency(Currency currency);

boolean registerCurrency(Currency currency, int gradationQuantity, boolean useSIPrefix, int decimalPlaces, boolean useSymbol,
String thousandSeperator, String decimalSeperator, LinkedHashMap<Double, String> siPrefix);
```
The first method is a shortcut for those who don't have special properties for format output.<br>
Now the process follows:
```
//The gradations are set up here. Here as an example for gold, silver and copper
// 1 gold = 100 silver = 10000 copper

ArrayList<Gradation> gr = new ArrayList<>();
gr.add(new Gradation("Silver"), "Silver"), "Ag"), 100));
gr.add(new Gradation("Gold"), "Gold"), "Au"), 10000));

CurrencyGradation cg = new CurrencyGradation(new Gradation("Copper", "Copper", "Cu", 0), gr.toArray(new Gradation[0]));

Currency cu = new Currency() //Creation of a new currency
.setUnique(uniquename) //Unique name
.setStandardUnitWorth(1.0) //Exchange value for other currencies. Default is 1.0 (Theoretically not required)
.setExchangeable(false) //true if the currency should be exchangeable. (Theoretically not needed)
.setTaxationBeforeExchange(false) //Whether a transaction from this currency to another should be taxed (not required in theory)
.setCurrencyType(CurrencyType.DIGITAL)) //The currency type. It should be noted that only DIGITAL is currently supported.
.setCurrencyGradation(cg); //insertion of gradations

//Either apply the first registration method or the second. Here's the second.
//There are still 2 SIPrefixes installed, for which k = 1000 and

LinkedHashMap<Double, String> map = new LinkedHashMap<>();
map.put(SIPrefix.KILO.getDecimal(), "k")
map.put(SIPrefix.MEGA.getDecimal(), " million"));

registerCurrency(cu, 2, true, 2, false, ".", ",", map);
```
Your registration is complete. And as already said, this process has to be repeated every time the server is started in order to "load" the currency.<br>
If you now want to get your specific currency, you can solve it as follows:
```
EconomyCurrency yourcurrency = getCurrency("YourCurrencyName");
```

# TransactionHandling
The [TransactionHandling](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/subinterfaces/TransactionHandling.java) is where the actual Businesses run out.<br>
As with Vault, there is the `withdraw` and the `deposit`. The `transaction` is new and should be used early for a transaction between 2 accounts.<br>
With each action of these three, an account and the amount is always noted. During the transaction, the account will of course also indicate where the money goes.<br>
With IFH, you still have the following options, which can also be combined:
* Attach a transaction category and transaction comment. This becomes visible as a later transaction history.
* Taxes. The tax is given as a percentage (1.0 for 1% etc.). The `boolean taxAreExclusive` determines whether tax is added to the amount (Exclusive) or whether it is included in the amount (Inclusive). The "taxable" portion of the amount, if any, can then be deposited into a tax account held by the `withdraw` account owner.

So the full method looks like this:
```
EconomyAction transaction(Account withdraw, Account deposit, double amount, double taxInPercent, boolean taxAreExclusive, Account taxDepot,
OrdererType type, String ordererUUIDOrPluginName, String actionLogCategory, String actionLogComment);
```
Finally, the `OrdererType` and the `String ordererUUIDOrPluginName` remain in the method. Simply explained, it is the initiator or client of the transaction. There are 2 options left:
* `OrdererType.PLAYER`, this means a player, so a UUID should be specified in the following string.
* `OrderType.PLUGIN`, meaning a plugin or something similar. For example, a guild plugin abandoned the transaction because of a guild contribution.

# FormatOutput
The format output, i.e. the output, means the final chat output or something similar. Other than Vault is pretty much doable. The methods can be found in the [Economy.class](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/Economy.java).
```
String format(double amount, @Nonnull EconomyCurrency economyCurrency);

String format(double amount, @Nonnull EconomyCurrency economyCurrency, int gradationQuantity, int decimalPlaces,
boolean useSIPrefix, boolean useSymbol);

String format(double amount, @Nonnull EconomyCurrency economyCurrency, int gradationQuantity, int decimalPlaces,
boolean useSIPrefix, boolean useSymbol, String thousandSeperator, String decimalSeperator);
```
With the methods, the first one is to be used if all other values ​​are left to the standard.<br>
The two other methods allow a very precise definition of the output. The following are examples of the output with the values:
```
1 dollar = 100 cents
1 Gold = 100 Silver = 10,000 Copper
thousandSeperator = Seperation between Thousand (here ,)
decimalSeperator = DecimalSeperator (here .)
k = kilo(thousand), M = Mega(Million), G = Giga(Billion) ... [should be configurable]
gQ = gradationQuantity | SI = useSIPrefix | dP = decimalPlaces | uS = useIcon
F.e.:
* <br><b>$1,820</b> (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>0</b> | uS: < b>true</b>)
* <br><b>1,820.1$</b> (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>1</b> | uS: < b>true</b>)
* <br><b>1,820$10¢</b> (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>1</b> | uS : <b>true</b>)
* <br><b>1.8201 ¢</b> (gQ:<b>-1</b> | SI: <b>false</b> | dP: <b>1</b> | US: <b>true</b>)
* <br><b>1,820$10.0¢</b> (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>1</b> | uS : <b>true</b>)
* <br><b>$1,820</b> (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>0</b> | uS: < b>false</b>)
* <br><b>1,820.1 Dollars</b> (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>1</b> | uS: < b>false</b>)
* <br><b>1,820 dollars 10 cents</b> (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>0</b> | uS : <b>false</b>)
* <br><b>1,820 dollars 10.0 cents</b> (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>1</b> | uS : <b>false</b>)
* <br><b>1.8k Dollars</b> (gQ: <b>1</b> | SI: <b>true</b> | dP: <b>1</b> | uS: <b>false</b>)
* <br> => Now for rpg like currency
* <br><b>211 Au</b> (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>0</b> | uS: < b>true</b>)
* <br><b>211.13 Au</b> (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>2</b> | uS: < b>true</b>)
* <br><b>211 Au 13 Ag</b> (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>0</b> | uS : <b>true</b>)
* <br><b>211 Au 13 Ag 88 Cu</b> (gQ: <b>2</b> | SI: <b>false</b> | dP: <b>0</b> | US: <b>true</b>)
* <br><b>211 Au 13 Ag 88.0 Cu</b> (gQ: <b>2</b> | SI: <b>false</b> | dP: <b>1</b> | US: <b>true</b>)
* <br><b>211 Gold</b> (gQ: <b>0</b> | SI: <b>false</b> | dP: <b>0</b> | uS: < b>false</b>)
* <br><b>211 Gold 13 Silver</b> (gQ: <b>1</b> | SI: <b>false</b> | dP: <b>0</b> | uS : <b>false</b>)
* <br><b>211 Gold 13 Silver 88 Copper</b> (gQ: <b>2</b> | SI: <b>false</b> | dP: <b>0</b> | US: <b>false</b>)
* <br><b>21,113 Silver 88 Copper</b> (gQ:<b>-1</b> | SI: <b>false</b> | dP: <b>0</b> | US: <b>false</b>)
* <br><b>2,111,388 Copper</b> (gQ:<b>-2</b> | SI: <b>false</b> | dP: <b>0</b> | uS: <b>false</b>)
* <br><b>2,111,388.0 Copper</b> (gQ:<b>-2</b> | SI: <b>false</b> | dP: <b>1</b> | uS: <b>false</b>)
* <br><b>2.1M Copper</b> (gQ:<b>-2</b> | SI: <b>true</b> | dP: <b>1</b> | uS : <b>false</b>)
```
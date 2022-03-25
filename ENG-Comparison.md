The irony is when IFH was almost ready for release (March 2022) I heard/read about a similar project. Therefore it is also only logical to compare this with IFH. I just cheekily use their rating with Vault itself.
(Props to the developers of [Treasury](https://github.com/lokka30/Treasury/wiki) for the *same* idea^^ as of 03/23/2022).

`🟢 = outstanding`, `🟡 = satisfactory`, `🟠 = limited`, `🔴 = very limited`

||IFH|Treasury|Vault|Statement|
|-----|-----|-----|-----|-----|
|Adoption|🟠|🔴|🟢|Vault has been around for a very long time and laid the foundation for economy communication, especially with the economy system. As a developer of IFH, this has already been installed in several systems by myself and will be expanded further.|
|Documentation<br>(Wiki & javadocs)|🟠|🟢|🟡|IFH is not yet sufficiently explained and documented in many places, but that should change.|
|Simplicity of use|🟠|🟡|🟢|IFH is not that easy because of the incomplete documentation. While Treasury and Vault are better to use.|
|Time since release|🔴|🔴|🟢|Here I agree with Treasury Devs. The time has especially helped the adoption. IFH: end of March 2022, Treasury: Jan 2022|
|Stability|🟡|❓|🟡|IFH has already taken a few internal hurdles and so far no shaky situation has arisen.|
|Multi-platform|🟡|🟢|🔴|Treasury to be platform independent(pending for me.) IFH will only support Bungeecord and Spigot, which is a significant advantage over Vault.|
|Quality Support|🟢|🟢|🔴|Treasury and IFH both have a discord. Vault only has very rudimentary email support.|
|Concurrency|🔴|🟢|🔴|IFH and Vault both have no asynchronous behavior. (I myself haven't gained enough knowledge to implement this completely and passably. However, I wrote my EconomyPlugin AEP asynchronously (at least somewhat^^)|
|Willing to change|🟢|🟢|🔴|Just like Treasury, IFH will keep its code up to date as much as possible, other like Vault that hasn't made much changes in about 7 years.|
|Non-Bloated APIs|🟡|🟢|🟢|Since IFH intent seems to go a little further than Treasury and much further than Vault, it's only normal to have things you don't need for specific plugins.|
|Adaptation of UUIDs|🟢|🟢|🟠|Unlike Vault, which uses OfflinePlayer Object, IFH also uses UUIDs.|
|Non-player accounts|🟢|🟢|🟠|Accounts are not tied to players like in Vault. For this purpose, the Vault banking system only has one owner. Which is not for a good implementation. In addition, IFH enables servers and NPC accounts of all kinds.|
|Multi-Currency|🟢|🟢|🔴|Vault does not support this. Treasury already.|
|Code Quality|🟠|🟢|🟠|I admit I'm not the best when it comes to coding. I taught everything myself, so I didn't really internalize the "common sense". ;)|
|Multi-world|🟡|🟡|🟡|IFH doesn't fully support Multi-World, rather indirectly by "loading" currencies in the actual EconomyPlugin.|
|EconomyResponse|🟢|🟢|🟠|At IFH, the EconomyResponse is also outsourced to a separate class and also offers a few things that Treasury does not have, such as the transaction between two accounts.|
|Transaction history|🟢|🟡|🔴|IFH provides an additional message in addition to the category for the withdrawal to better classify what was done.|
|Transaction events|🔴|🟢|🔴|IFH does not use events for the transaction.|
|Those were the differences Treasury listed, now follows what IFH has to add.|
|Transaction & Taxes|🟢|🔴|🔴|IFH, unlike Treasury and Vault, can include taxes right away. It also indicates whether the tax is included or excluded from the amount. In addition, IFH can transfer the taxes directly to a third account.|
|Currency Tiers|🟢|🟠|🔴|While Treasury enhances the currency itself (symbol, isprimary, etc.) it also ignores the concept of tiering. Because even if modern currencies only have a major and a minor, treasury only has the major. (Dollar = Major, Cent = Minor) IFH can create several levels. E.g. gold, silver and copper (and more if you want)|
|Format method|🟢|🟡|🔴|Treasury uses a precision as the most recent. IFH, on the other hand, can do much more. In addition to the precision, you can specify SIP refixes, thousands and decimal separators, whether to use the symbol or the name of the currency and which of the gradations to display. See [here](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/Economy.java)|
|AccountManagement|🟢|🟡|🔴|Although Treasury has implemented some sort of AccountPermission system, it hasn't gone far enough. Because it only defines WITHDRAW, DEPOSIT, BALANCE and MODIFY-PERMISSION. IFH, on the other hand, still has insight n of logs, change of ownership, notification of transaction, set default account and administrate account.|
|Account category & type|🟢|🔴|🔴|IFH divides accounts into a type (wallet & bank) and into one of the different categories. What Treasury doesn't do. The point here is that with IFH, the individual plugins of the different categories can later access special accounts through the default accounts, which is not possible with Treasury.|
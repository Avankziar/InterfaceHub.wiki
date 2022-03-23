Die Ironie ist, als IFH fast vor der Veröffentlichung stand (März 2022), habe ich von einem ähnlichen Projekt gehört/gelesen. Deshalb ist es auch nur logisch, dies auch mit IFH zu Vergleichen. Dazu nutze ich einfach frech deren Bewertung mit Vault selbst.
(Props an die Entwickler von [Treasury](https://github.com/lokka30/Treasury/wiki) für die *selbe* Idee^^ Stand 23.03.2022).

`🟢 = hervorstechend`, `🟡 = befriedigend`, `🟠 = limitiert`, `🔴 = sehr limitiert`

||IFH|Treasury|Vault|Erklärung|
|-----|-----|-----|-----|-----|
|Adoption|🟠|🔴|🟢|Vault ist schon sehr lange vorhanden und hat vorallem mit dem Economysystem damals den Grundstein der Economykommunikation gelegt. Als Entwickler von IFH, ist dies auch schon in mehreren System von mir selbst verbaut und wird noch weiter ausgebaut.|
|Dokumentation<br>(Wiki & javadocs)|🟠|🟢|🟡|IFH ist an vielen Stellen noch nicht ausreichend erklärt und dokumentier, doch das soll sich ändern.|
|Einfachheit in der Nutzung|🟠|🟡|🟢|IFH ist wegen der noch nicht vollständigen Dokumentation, noch nicht so einfach. Während Treasury bzw. Vault besser zu nutzen sind.|
|Zeit seit der Veröffentlichung|🔴|🔴|🟢|Hier stimme ich mit Treasury Devs überein. Die Zeit hat vorallem der Adoption geholfen. IFH: Ende März 2022, Treasury: Jan 2022|
|Stabilität|🟡|❓|🟡|IFH hat schon einige Interne Hürdenläufe genommen und soweit ist keine wacklige Situation aufgekommen.|
|Multi-platform|🟡|🟢|🔴|Treasury soll Plattformunabhängig sein(Steht noch für mich aus.) IFH wird nur Bungeecord und Spigot unterstützen, was aber schon ein bedeutender Vorteil gegenüber Vault ist.|
|Qualität Support|🟢|🟢|🔴|Treasury und IFH haben beide einen Discord. Vault hat nur einen sehr rudimentären Email Support.|
|Concurrency|🔴|🟢|🔴|IFH sowie Vault haben beide kein Asynchrones Verhalten. (Ich selbst habe noch nicht genug Wissen erlangt um das vollständig und passabel umzusetzen. Jedoch habe ich mein EconomyPlugin AEP asynchron geschrieben (zumindest etwas^^)|
|Wille zur Änderung|🟢|🟢|🔴|Genau wie Treasury, wird IFH seinen Code soweit es geht aktuell halten, anderes wie Vault, dass seit etwa 7 Jahren keine großen Änderungen gemacht hat.|
|Non-Bloated APIs|🟡|🟢|🟢|Da IFH Absicht scheinbar etwas weiter als Treasury und viel weiter als Vault geht, ist dies nur normal, dass man Dinge hat, die man für spezielle Plugins nicht braucht.|
|Adaption von UUIDs|🟢|🟢|🟠|Anders als Vault, welcher OfflinePlayer Object nutzt, nutzt IFH auch UUIDs.|
|Nicht-Spieler accounts|🟢|🟡|🟠|Accounts sind nichts an Spieler gebunden, wie in Vault. Dazu ist das Bankensystem von Vault nur mit einem Owner versehen. Was nicht für eine gute Implementation ist. Dazu ermöglich IFH aber noch Server und NPC Accounts jedlicher Art.|
|Multi-Währungen|🟢|🟢|🔴|Vault unterstützt dies nicht. Treasury schon.|
|Code Qualtität|🟠|🟢|🟠|Ich gebe zu, ich bin nicht der Beste in Sachen Coding. Alles selbst beigebracht somit habe ich auch die "Commen Sense" nicht wirklich verinnerlicht. ;)|
|Multi-world|🟡|🟡|🟡|IFH unterstützt Multi-World nicht ganz, eher indirekt durch das "Laden" von Währungen im eigentlichen EconomyPlugin.|
|EconomyResponse|🟢|🟢|🟠|Bei IFH ist die EconomyResponse auch in einer Separaten Klasse ausgelagert und bieten auch ein paar Dinge die Treasury nicht hat, wie die Transaktion zwischen zwei Accounts.|
|Transaktion history|🟢|🟡|🔴|IFH stellt neben der Kategorie für die Abhebung, auch eine zusätzliche Nachricht bereit, um besser einzuordnen, was gemacht wurde.|
|Transaktion events|🔴|🟢|🔴|IFH nutzt für die Transaktion keine Events.|
|Das waren die Unterschiede die Treasury aufgelistet hatte, nun folgt dem was IFH hinzuzufügen hat.|
|Transaktion & Steuern|🟢|🔴|🔴|IFH kann, anderes als Treasury und Vault die Steuern gleich mit einberechnen. Dazu gibt es an, ob die Steuer inklusive oder Exklusie vom Betrag ist. Zusätzlich kann IFH die Steuern direkt auf einen dritte Account überweisen.|
|Währungsstufen|🟢|🟠|🔴|Auch wenn Treasury die Währung an sich verbessert (Symbol, istPrimär etc.) so lässt sie auch das Konzept der Abstufung außer Acht. Denn auch wenn moderene Währungen nur einen Major und Minor haben, hat Treasury nur den Major. (Dollar = Major, Cent = Minor) IFH kann dageben noch mehrere Abstufenen erschaffen. Bspw. Gold, Silber und Kupfer (und mehr, wenn man möchte)|
|Format-Methode|🟢|🟡|🔴|Treasury benutzt als Neuestens eine Präzisionsangabe. IFH kann dagegen viel mehr. Neben der Präzision, kann man SIPrefixe, Tausender und Dezimalseperatoren angeben, dazu noch ob man das Symbol oder den Namen der Währung nutzt sowie lässt sich angeben, welcher der Abstufungen angezeigt werden. Siehe [hier](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/spigot/economy/Economy.java)|
|AccountManagement|🟢|🟡|🔴|Obwohl Treasury eine Art AccountPermission System eingebaut hat, ist dies nicht weit genug gegangen. Denn es definiert nur WITHDRAW, DEPOSIT, BALANCE und MODIFY-PERMISSION. IFH hat dagegen noch das Einsehen von Logs, Eigentümeränderung, Notifikation bei Transaktion, Defaultaccount setzen und Account administrieren.|
|Account Kategorie & Type|🟢|🔴|🔴|IFH teil Accounts in einen Type (Wallet & Bank) sowie in eine der verschiedenen Kategorie. Was Treasury nicht macht. Der Punkt hier ist, dass bei IFH später die einzelnen Plugins der verschiedenen Kategorien auf spezielle Accounte zugreifen können durch die Defaultaccounts, was bei Treasury nicht geht.|

# Economy
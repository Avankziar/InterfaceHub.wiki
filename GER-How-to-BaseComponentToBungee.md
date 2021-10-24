# Wie wende ich das Interface BaseComponentToBungee an?

Wie [hier](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/interfacehub/spigot/interfaces/BaseComponentToBungee.java) zu lesen, gibt es bei dem Interface immer den Parameter `ArrayList<ArrayList<BaseComponent>> message`. Während alle anderen Parameter selbsterklärend sind, werde ich diesen Parameter kurz erläutern was es sich damit auf sich hat.

InterfaceHub definiert EINE Nachricht als `ArrayList<BaseComponent>`, bedeutet eine seperate Nachricht wird aus diesem hier erstellt. Die weitere Verschachtellung in `ArrayList<ArrayList<BaseComponent>>` bedeutet, dass es mehrere Nachrichten sind.

# Wie erstelle ich eine ArrayList<BaseComponent>?
Man definiert bspw. 2 TextComponents mit ClickEvent und HoverEvent.
Dazu nutzen wir die implementierte Hilfe von IFH, die ChatApi
```
public void sendAArrayListBaseComponent()
{
	TextComponent tc1 = ChatApi.apiChat("&dYour message ... ",
			ClickEvent.Action.SUGGEST_COMMAND, "Text which comes in your ChatLine(Ingame)",
			HoverEvent.Action.SHOW_TEXT, "Your HoverText with &cColor!~!~&aLine2");
	TextComponent tc2 = ChatApi.hoverEvent("with &dColor!",
			HoverEvent.Action.SHOW_TEXT, "Your HoverText with &cColor!~!~&aLine2");
	ArrayList<BaseComponent> list = new ArrayList<>();
	list.add(tc1);
	list.add(tc2);
	TextComponent tc3 = ChatApi.apiChat("&dYour second message ... ",
			ClickEvent.Action.RUN_COMMAND, "Text which will be executed as as Chat or Command.",
			HoverEvent.Action.SHOW_TEXT, "Your HoverText with &cColor!~!~&aLine2");
	TextComponent tc4 = ChatApi.hoverEvent("with &dColor!",
			HoverEvent.Action.SHOW_TEXT, "Your HoverText with &cColor!~!~&aLine2");
	ArrayList<BaseComponent> list2 = new ArrayList<>();
        list2.add(tc3);
	list2.add(tc4);
	ArrayList<ArrayList<BaseComponent>> listInList = new ArrayList<>();
	listInList.add(list);
	listInList.add(list2);
	plugin.getBaseComponentToBungee().sendMessage(listInList); //getBaseComponentToBungee() is your IFH provider class.
        //The First Message is: &dYour message ... with &dColor!
	//The Second Message is: &dYour second message ... with &dColor!
}
```

Somit haben wir eine mehrfache Nachricht herausgegeben mit Hover und ClickEvents.
Damit hat man pro Nachricht 1 Click und 2 HoverEvents. Natürlich kann man mehrere Event in eine Nachricht bauen. Einfach den oben gezeigten Code, mehrfach anhängen und in die Listen eintragen.
# How do I apply the BaseComponentToBungee interface?

As you can read [here](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/interfacehub/spigot/interfaces/BaseComponentToBungee.java), the interface always has the parameter `ArrayList<ArrayList<BaseComponent>> message`. While all other parameters are self-explanatory, I will explain this parameter briefly what it is all about.

InterfaceHub defines ONE message as `ArrayList<BaseComponent>`, meaning a separate message is created from this one. The further nesting in `ArrayList<ArrayList<BaseComponent>>` means that there are multiple messages.

# How do I create an ArrayList<BaseComponent>?
For example, we define 2 TextComponents with ClickEvent and HoverEvent.
For this we use the implemented help of IFH, the ChatApi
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
			ClickEvent.Action.RUN_COMMAND, "Text which will be executed as Chat or Command.",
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

So we have issued a multiple message with Hover and ClickEvents.
So you have 1 Click and 2 HoverEvents per message. Of course you can build multiple events into one message. Just append the code shown above, multiple times and enter them in the lists.
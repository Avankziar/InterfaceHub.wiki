Da die Integration jedes Interfaces verschieden und doch immer gleich ist, folgt hier die Erklärung wie man dies bewerkstelligt.
Dazu sei noch gesagt, IFH ermöglich neben der normalen Spigot (Und deren Forks[Paper, etc.]) Integration auch die Bungeecord (Und deren Forks[Waterfall etc.] Seite. Dort ist die Integration jedoch etwas anders. Mehr dazu unten. Um zu erkennen, welches Interface für welche Ebene der Server gedacht ist, sieht man an dem Packagenamen.
* *main.java.me.avankziar.ifh.**spigot**.economy.Economy.class* ist bspw. die Spigot Integration für die Economy.
* *main.java.me.avankziar.ifh.**bungee**.economy.Economy.class* ist dagegen die Bungeecord Integration für die Economy.

Warum man diese Unterschiede macht, hat mit Ebenen, Spigot und Bungeecord, selbst zu tun. Ein simples Beispiel ist der Spieler an sich. Auf Spigot ist das der *Player*, während es auf Bungeecord es der *ProxiedPlayer* ist. Diese Unterschiede sorgen für diese Unterteilung.<br>
Es gibt aber auch den Fall, dass es für Beide Ebenen in Ordung ist, es zu implementieren. Dies ist bspw.
* *main.java.me.avankziar.ifh.*general*.economy.account.AccountType.class* ist bspw. eine Enumklasse. Es wird aber deswegen in beiden Economy Ebenen gebraucht, da es zu keinen Komplikationen führt.

# Provider (Spigot)
Der Provider, ist der eigentliche *zur Verfügung* stellende, also das Plugin, welches bspw. den Teleport über Server für alle anderen Plugins durchführt.<br>
Um als Provider etwas zu Verfügung zu stellen, geht man wie folgt vor:
```
//Hier die Mainklasse

private TeleportProvider tpprovider; //Die eigene Klasse, wo die Integration stattfindet.

public void onEnable() //Die Startmethode in der Mainklasse
{
	setupIFHProvider();
}

public TeleportProvider getTeleport() //Gettermethode
{
    return tpprovider;
}

private void setupIFHProvider() //Die Integrationmethode, damit können alle Plugin später eure Plugin für den Teleport nutzen.
{      
    if(!plugin.getServer().getPluginManager().isPluginEnabled("InterfaceHub")) 
    {
    	return;
    }
    tpprovider = new TeleportProvider(plugin);
    plugin.getServer().getServicesManager().register(
    main.java.me.avankziar.ifh.spigot.teleport.Teleport.class, // < Der Klue ist, wenn Ihr andere Interfaces integrieren möchtet, muss dieser Pfad
                                                               // geändert werden.
    tpprovider,
    this,
    ServicePriority.Normal);
    log.info("YourPlugin" + " detected InterfaceHub >>> Teleport.class is provided!");
}

//---------------------------------------------------
//Hier die neue Klasse, wo alle Methoden stattfinden

import main.java.me.avankziar.ifh.spigot.teleport.Teleport;

public class TeleportProvider implements Teleport
{
    public TeleportProvider()
    {
	//Hier deine Klasseninitiirung
    }

    //Hier kommen alle Methoden dieser Interface namens Teleport
}
```

# Consumer (Spigot)
Als Verbraucher, habt ihr viel weniger Arbeit, denn Ihr müsst euch nicht mit der kompletten Integrierung des Interfaces beschäftigen.
```
private Teleport tpConsumer; //Eure Variable

public void onEnable() //Eure Startmethode in der Mainklasse
{
    setupIFHConsumer();
}

public Teleport getTeleport() //Gettermethode
{
    return this.tpConsumer;
}

private void setupIFHConsumer() //Integrationmethode für den Verbraucher
{ 
    if(!plugin.getServer().getPluginManager().isPluginEnabled("InterfaceHub")) 
    {
        return;
    }
    new BukkitRunnable()
    {
        int i = 0;
        @Override
        public void run()
        {
            if(i == 20)
            {
       	    cancel();
    	    return;
    	    }
    	    RegisteredServiceProvider<main.java.me.avankziar.ifh.spigot.teleport.Teleport> rsp = 
    	                getServer().getServicesManager().getRegistration(Teleport.class);
    	    if (rsp == null) 
    	    {
    	        i++;
    	        return;
    	    }
    	    tpConsumer = rsp.getProvider();
    	    log.info("YourPlugin" + " detected InterfaceHub >>> Teleport.class is consumed!");
    	    cancel();
        }
    }.runTaskTimer(this, 20L, 20*2);
}
```

Nun aber warum nutze ich beim Verbraucher einen BukkitRunnable? Ganz einfach, da Plugin nach unterschiedlicher Reihenfolge geladen werden, kann man nicht immer zu 100% davon ausgehen, dass die Plugins geladen sind. Denn und das ist halt der Klue, bei den *Depend:* muss man ja nur InterfaceHub angeben, nicht jedes Plugin, welches den Provider stellt! (Das ist ja die Idee ;))
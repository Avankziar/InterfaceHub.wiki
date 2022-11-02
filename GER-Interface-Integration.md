Da die Integration jedes Interfaces verschieden und doch immer gleich ist, folgt hier die Erklärung wie man dies bewerkstelligt.
Dazu sei noch gesagt, IFH ermöglich neben der normalen Spigot (Und deren Forks[Paper, etc.]) Integration auch die Bungeecord (Und deren Forks[Waterfall etc.] Seite. Dort ist die Integration jedoch etwas anders. Mehr dazu unten. Um zu erkennen, welches Interface für welche Ebene der Server gedacht ist, sieht man an dem Packagenamen.
* *main.java.me.avankziar.ifh.**spigot**.economy.Economy.class* ist bspw. die Spigot Integration für die Economy.
* *main.java.me.avankziar.ifh.**bungee**.economy.Economy.class* ist dagegen die Bungeecord Integration für die Economy.

Warum man diese Unterschiede macht, hat mit Ebenen, Spigot und Bungeecord, selbst zu tun. Ein simples Beispiel ist der Spieler an sich. Auf Spigot ist das der *Player*, während es auf Bungeecord es der *ProxiedPlayer* ist. Diese Unterschiede sorgen für diese Unterteilung.<br>
Es gibt aber auch den Fall, dass es für Beide Ebenen in Ordung ist, es zu implementieren. Dies ist bspw.
* *main.java.me.avankziar.ifh.**general**.economy.account.AccountType.class* ist bspw. eine Enumklasse. Es wird aber deswegen in beiden Economy Ebenen gebraucht, da es zu keinen Komplikationen führt.

# Provider (Spigot)
Der Provider, ist der eigentliche *zur Verfügung* stellende, also das Plugin, welches bspw. den Teleport über Server für alle anderen Plugins durchführt.<br>
Um als Provider etwas zu Verfügung zu stellen, geht man wie folgt vor:
```
//Hier die Mainklasse
import org.bukkit.plugin.ServicePriority;

private EconomyProvider economyProvider; //Die eigene Klasse, wo die Integration stattfindet.

public void onEnable() //Die Startmethode in der Mainklasse
{
	setupIFHProvider();
}

public EconomyProvider getEconomy() //Gettermethode
{
    return economyProvider;
}

private void setupIFHProvider() //Die Integrationmethode, damit können alle Plugin später eure Plugin die Economy nutzen.
{      
    if(!plugin.getServer().getPluginManager().isPluginEnabled("InterfaceHub")) 
    {
    	return;
    }
    economyProvider = new EconomyProvider(plugin);
    plugin.getServer().getServicesManager().register(
    main.java.me.avankziar.ifh.spigot.economy.Economy.class, // < Der Klue ist, wenn Ihr andere Interfaces integrieren möchtet, muss dieser Pfad
                                                               // geändert werden.
    economyProvider,
    this,
    ServicePriority.Normal);
    getLogger.info("YourPlugin" + " detected InterfaceHub >>> Economy.class is provided!");
}

//---------------------------------------------------
//Hier die neue Klasse, wo alle Methoden stattfinden

import main.java.me.avankziar.ifh.spigot.economy.Economy;

public class EconomyProvider implements Economy
{
    public EconomyProvider()
    {
	//Hier deine Klasseninitiirung
    }

    //Hier kommen alle Methoden dieser Interface namens Economy
}
```

# Consumer (Spigot)
Als Verbraucher, habt ihr viel weniger Arbeit, denn Ihr müsst euch nicht mit der kompletten Integrierung des Interfaces beschäftigen.
```
import org.bukkit.plugin.RegisteredServiceProvider;
import org.bukkit.plugin.ServicePriority;

private Economy economyConsumer; //Eure Variable

public void onEnable() //Eure Startmethode in der Mainklasse
{
    setupIFHConsumer();
}

public Economy getEconomy() //Gettermethode
{
    return this.economyConsumer;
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
    	    RegisteredServiceProvider<main.java.me.avankziar.ifh.spigot.economy.Economy> rsp = 
    	                getServer().getServicesManager().getRegistration(Economy.class);
    	    if (rsp == null) 
    	    {
    	        i++;
    	        return;
    	    }
    	    economyConsumer = rsp.getProvider();
    	    getLogger.info("YourPlugin" + " detected InterfaceHub >>> Economy.class is consumed!");
    	    cancel();
        }
    }.runTaskTimer(this, 20L, 20*2);
}
```

Nun aber warum nutze ich beim Verbraucher einen BukkitRunnable? Ganz einfach, da Plugin nach unterschiedlicher Reihenfolge geladen werden, kann man nicht immer zu 100% davon ausgehen, dass die Plugins geladen sind. Denn und das ist halt der Klue, bei den *Depend:* muss man ja nur InterfaceHub angeben, nicht jedes Plugin, welches den Provider stellt! (Das ist ja die Idee ;))

# Provider (Bungeecord)
Das Problem bei Bungeecord ist, dass es den Vorgang von der Spigot-Ebene nicht nutzen kann, weil das alles Bukkit-Klassen und Evente sind. IFH hat sich Abhilfe geschafft, indem es den ganzen Kram auf die Bungeecord-Ebene zu Verfügung stellt.

```
//Die Mainklasse
import main.java.me.avankziar.ifh.bungee.plugin.ServicePriority;

private EconomyApi economyProvider; //Eure Variable

public void onEnable() 
{
    setupIFHProvider();
}

private boolean setupIFH()
{
    InterfaceHub ifh = InterfaceHub.plugin;
    if(ifh == null) 
    {
	log.severe("IFH is not set in the Plugin " + pluginName + "! Disable plugin!");
	//Shutdown?
    	return false;
    }
    economyProvider = new EconomyApi(plugin);
    ifh.getServicesManager().register(
        main.java.me.avankziar.ifh.bungee.economy.Economy.class,
        economyProvider,
        this,
        ServicePriority.Normal);
    	getLogger.info("YourPlugin" + " detected InterfaceHub >>> Economy.class is provided!");
    return false;
}

//--------------------------------
//Hier die Integrationklasse

public class EconomyApi implements Economy
{
    public IFHApi()
    {
        //Die Initiirungsmethode der Klasse
    }

    //Hier kommen alle Methoden dieser Interface namens Economy 
}
```

Wie ihr seht, ist das eigentlich nicht viel anderes als wie auf der Spigot-Ebene, der Teufel liegt im Detail. Denn wenn Ihr euch den Import anschaut, so seht ihr, dass dieser verschieden ist. Denn im Bungeecord wird alles von InterfaceHub gestellt und nicht von Bukkit. (Liegt natürlich auch daran, dass wir hier Bungeecord und nicht Bukkit haben. Aber auch Bungeecord hat sowas nicht).

# Consumer (Bungeecord)
```
import main.java.me.avankziar.ifh.bungee.InterfaceHub;
import main.java.me.avankziar.ifh.bungee.economy.Economy;
import main.java.me.avankziar.ifh.bungee.plugin.RegisteredServiceProvider;
import main.java.me.avankziar.ifh.bungee.plugin.ServicePriority;

private Economy economyConsumer;
private ScheduledTask runIFHConsumer;
	
private void setupIFHConsumer()
{
    InterfaceHub ifh = InterfaceHub.plugin;
    if(ifh == null) 
    {
	log.severe("IFH is not set in the Plugin " + pluginName + "! Disable plugin!");
	//Shutdown?
    	return;
    }
    runIFHConsumer = getProxy().getScheduler().schedule(this, new Runnable()
    {
	int i = 0;
	@Override
	public void run()
	{
	    if(i == 20)
	    {
	    	runIFHConsumer.cancel();
			return;
	    }
	    RegisteredServiceProvider<Economy> rsp = ifh.getServicesManager().getRegistration(
                           		 main.java.me.avankziar.ifh.bungee.economy.Economy.class);
	    if(rsp == null) 
	    {
	    	i++;
	        return;
	    }
	    economyConsumer = rsp.getProvider();
	    runIFHConsumer.cancel();
	    getLogger().info("YourPlugin" + " detected InterfaceHub >>> Economy.class is consumed!");
	}
    }, 2L*1000, 50L, TimeUnit.MILLISECONDS);
}
```

Auch hier, das ist schon ähnlich, aber doch verschieden. Der Import ist anderes, sowie der Runnable, denn auf dem Bungeecord ist das alles etwas anders.
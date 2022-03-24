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
    main.java.me.avankziar.ifh.spigot.economy.Economy.class, // < The klue is, if you want to integrate other interfaces, this path needs to be
                                                               // be changed.
    economyProvider,
    this,
    ServicePriority.Normal);
    getLogger.info("YourPlugin" + " detected InterfaceHub >>> Economy.class is provided!");
}

//---------------------------------------------------
//Here is the new class where all methods take place

import main.java.me.avankziar.ifh.spigot.economy.Economy;

public class EconomyProvider implements Economy
{
    public EconomyProvider()
    {
	//Here is your class initiation
    }

    //Here come all methods of this interface named Economy
}
```

# Consumer (Spigot)
As a consumer, you have much less work, because you don't have to deal with the complete integration of the interface.
```
import org.bukkit.plugin.RegisteredServiceProvider;
import org.bukkit.plugin.ServicePriority;

private economy economyConsumer; //your variable

public void onEnable() //your start method in main class
{
    setupIFHConsumer();
}

public Economy getEconomy() //Get method
{
    return this.economyConsumer;
}

private void setupIFHConsumer() //Integration method for consumer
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
    	    RegisteredServiceProvider<main.java.me.avankziar.ifh.spigot.economy.Economy> rsp =. 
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

Now why do I use a BukkitRunnable for the consumer? Simple, because plugins are loaded in different order, you can't always assume 100% that the plugins are loaded. Because and that's just the Klue, with the *Depend:* you have to specify yes only InterfaceHub, not each plugin, which provides the provider! (That's the idea ;))

# Provider (Bungeecord)
The problem with Bungeecord is that it can't use the process from the spigot layer because it's all bukkit classes and evts. IFH has remedied this by making all the stuff available on the bungeecord layer.

```
//The main class
import main.java.me.avankziar.ifh.bungee.plugin.ServicePriority;

private EconomyApi economyProvider; //your variable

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
//Here the integration class

public class EconomyApi implements Economy
{
    public IFHApi()
    {
        //The initiation method of the class
    }

    //Here come all methods of this interface named Economy 
}
```

As you can see, this is actually not much different than how it is at the spigot level, the devil is in the details. Because if you look at the import you will see that it is different. Because in the bungeecord everything is put by InterfaceHub and not by Bukkit. (Of course, this is also due to the fact that we have Bungeecord here and not Bukkit. But also Bungeecord doesn't have something like this).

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

Again, this is already similar, but different. The import is different, as well as the runnable, because on the bungeecord it's all a bit different.
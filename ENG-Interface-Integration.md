Since the integration of each interface is different and yet always the same, here is the explanation of how to do it.
In addition to the normal Spigot (and its forks [Paper, etc.]) integration, IFH also allows the Bungeecord (and its forks [Waterfall, etc.]) side. But there the integration is a bit different. More about this below. To recognize which interface is meant for which level of the server, you can see from the package name.
* *me.avankziar.ifh.**spigot**.economy.class* is for example the Spigot integration for the Economy.
* *me.avankziar.ifh.**bungee**.economy.Economy.class* is the bungee cord integration for the economy.
* *me.avankziar.ifh.**velocity**.economy.Economy.class* is the velocity integration for the economy.

Why you make these differences has to do with layers, spigot and bungeecord, themselves. A simple example is the player itself. On Spigot it is the *Player*, while on Bungeecord it is the *ProxiedPlayer*. These differences make for this subdivision.<br>
However, there is also the case that it is okay for both levels to implement it. This is for example.
* *me.avankziar.ifh.**general**.economy.account.AccountType.class* is for example an enum class. But it is needed in both economy levels because it does not lead to any complications.

# Provider (Spigot)
The provider, is the actual *provider*, i.e. the plugin, which for example performs the teleport via server for all other plugins.
Um als Provider etwas zu Verfügung zu stellen, geht man wie folgt vor:
```
//Hier die Mainklasse
import org.bukkit.plugin.ServicePriority;

private EconomyProvider economyProvider; //The own class, where the integration takes place.

public void onEnable() //The start method in the main class
{
	setupIFHProvider();
}

public EconomyProvider getEconomy() //Gettermethode
{
    return economyProvider;
}

private void setupIFHProvider() //The integration method, so that all plugin can later use your plugin the economy.
{      
    if(!plugin.getServer().getPluginManager().isPluginEnabled("InterfaceHub")) 
    {
    	return;
    }
    economyProvider = new EconomyProvider(plugin);
    plugin.getServer().getServicesManager().register(
    me.avankziar.ifh.spigot.economy.Economy.class, // < The klue is, if you want to integrate other interfaces, this path needs to be
                                                               // be changed.
    economyProvider,
    this,
    ServicePriority.Normal);
    getLogger.info("YourPlugin" + " detected InterfaceHub >>> Economy.class is provided!");
}

//---------------------------------------------------
//Here is the new class where all methods take place

import me.avankziar.ifh.spigot.economy.Economy;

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
    	    RegisteredServiceProvider<me.avankziar.ifh.spigot.economy.Economy> rsp =. 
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
import me.avankziar.ifh.bungee.plugin.ServicePriority;

private EconomyApi economyProvider; //your variable

public void onEnable() 
{
    setupIFHProvider();
}

private boolean setupIFH()
{
    IFH ifh = IFH.plugin;
    if(ifh == null) 
    {
	log.severe("IFH is not set in the Plugin " + pluginName + "! Disable plugin!");
	//Shutdown?
    	return false;
    }
    economyProvider = new EconomyApi(plugin);
    ifh.getServicesManager().register(
        me.avankziar.ifh.bungee.economy.Economy.class,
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
import me.avankziar.ifh.bungee.IFH;
import me.avankziar.ifh.bungee.economy.Economy;
import me.avankziar.ifh.bungee.plugin.RegisteredServiceProvider;
import me.avankziar.ifh.bungee.plugin.ServicePriority;

private Economy economyConsumer;
private ScheduledTask runIFHConsumer;
	
private void setupIFHConsumer()
{
    IFH ifh = IFH.plugin;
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
                           		 me.avankziar.ifh.bungee.economy.Economy.class);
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

# Provider (Velocity)
The problem with Velocity, as with Bungeecord, is that it cannot use the process from the spigot level because these are all Bukkit classes and events. IFH has also remedied this by making all the stuff available on the Velocity level.

```
import me.avankziar.ifh.velocity.IFH;
import me.avankziar.ifh.velocity.economy.Economy;
import me.avankziar.ifh.velocity.plugin.RegisteredServiceProvider;
import me.avankziar.ifh.velocity.plugin.ServicePriority;

private IFHEcoProvider economyProvider; //Your variable

public void onEnable() 
{
    setupIFHProvider();
}

private boolean setupIFH()
{
    Optional<PluginContainer> ifhp = getServer().getPluginManager().getPlugin("interfacehub");
    Optional<PluginContainer> plugin = getServer().getPluginManager().getPlugin(pluginname.toLowerCase());
    if (ifhp.isEmpty()) 
    {
        logger.info(pluginname + " dont find InterfaceHub!");
        return;
    }
        me.avankziar.ifh.velocity.IFH ifh = IFH.getPlugin();
        try
        {
    	    IFHEcoProvider cp = new IFHEcoProvider(getPlugin());
            ifh.getServicesManager().register(
             		me.avankziar.ifh.velocity.economy.Economy.class,
             		cp, plugin.get(), ServicePriority.Normal);
            logger.info(pluginname + " detected InterfaceHub >>> Economy.class is provided!");
    		
        } catch(NoClassDefFoundError e) {}
}

//--------------------------------
//Here the integration class

import me.avankziar.ifh.velocity.economy.Economy;

public class IFHEcoProvider implements Economy
{
    public IFHEcoProvider()
    {
        //Die Initiirungsmethode der Klasse
    }

    //Here are all the methods of this interface called Economy 
}
```

# Consumer (Velocity)
```
import me.avankziar.ifh.velocity.IFH;
import me.avankziar.ifh.velocity.economy.Economy;
import me.avankziar.ifh.velocity.plugin.RegisteredServiceProvider;
import me.avankziar.ifh.velocity.plugin.ServicePriority;

private Economy economyConsumer;
	
private void setupIFHConsumer()
{
	Optional<PluginContainer> ifhp = plugin.getServer().getPluginManager().getPlugin("interfacehub");
        if (ifhp.isEmpty()) 
        {
        	logger.info(pluginName + " dont find InterfaceHub!");
            return;
        }
        me.avankziar.ifh.velocity.IFH ifh = IFH.getPlugin();
        plugin.getServer().getScheduler().buildTask(plugin, (task) ->
	{
		try
		{
			RegisteredServiceProvider<PlayerTimes> rsp = ifh
		        	.getServicesManager()
		        	.getRegistration(PlayerTimes.class);
		if (rsp == null) 
		{
		        //log.info(pluginName + " detected InterfaceHub >>> Chat.class Provider is missing! Failing hooking!");
		        return;
		}
		        playerTimesConsumer = rsp.getProvider();
		        if(playerTimesConsumer != null)
		{
		    	logger.info(pluginName + " detected InterfaceHub >>> PlayerTimes.class is consumed!");
		    	task.cancel();
		}
		} catch(NoClassDefFoundError e)
		{
			task.cancel();
		}
	}).delay(15L*1000, TimeUnit.MILLISECONDS).repeat(25L, TimeUnit.MILLISECONDS).schedule();
        return;
}
```
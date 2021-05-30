# Description
InterfaceHub (IFH for short) spins the idea of the well-known Minecraft plugin **Vault** further. Where Vault only refer to permission, chat and economy, IFH would like to spread to the most diverse topics of the current Minecraft plugins.

The idea remains the same in the core. A generallized interface is provided for each topic, which is implemented by the provider and the consumer. The provider fills the methods with his own code, which can all be accessed by the consumers.

At the moment the number of provided interfaces of IFH is still very manageable, but many topics should find their place here.

Explanations in English can be found in the respective interfaces.

# Features
Currently provided interfaces are:
* [PlayerTimes](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/interfacehub/spigot/interfaces/PlayerTimes.java), everything related to player times (total, active and inactive).

# Future Features
* The old system of Vault
* Guilds
* Party system
* Citybuild
* Certain minigames
* ItemStack generators
* Inventory GUIs
* Jobs
* Pets
* Vote
* Special Currencies

# Installation
## Provider
As a provider you have to do a bit more than the buyer.
Before you register it in the Main class, you add IFH to your plugin as BuildPath.
After that you create a new class. In the example it is PlayerTimesAPI.class.

```
public class PlayerTimesAPI implements PlayerTimes
{
    private YourPlugin plugin;

    public PlayerTimesAPI(YourPlugin plugin)
    {
        this.plugin = plugin;
    }
}
```

This will then annotate an error that you should implement the methods. We do the same and at times fill in these methods with our own code.
After that we register this class in the main.

```
private static PlayerTimesAPI ptapi;

public void onEnable()
{
    setupPlayerTimes();
{

private void setupPlayerTimes()
{      
    if (plugin.getServer().getPluginManager().isPluginEnabled("InterfaceHub")) 
    {
	 ptapi = new PlayerTimesAPI(this);
         plugin.getServer().getServicesManager().register(
            main.java.me.avankziar.interfacehub.spigot.interfaces.PlayerTimes.class,
            ptapi,
            this,
            ServicePriority.Normal);
         return;
     }
}
```

And that was it. **But don't forget to add InterfaceHub as Depend or SoftDepend in your plugin.yml!**

## Consumer
As a consumer it is a bit easier.
In the Main class we create a variable.
```
public class YourPlugin extends JavaPlugin
{
  private PlayerTimes playerTimes = null;

  public void onEnable()
  {
      setupPlayerTimes();
  }

  private boolean setupPlayerTimes() 
  {
      if (Bukkit.getPluginManager().getPlugin("InterfaceHub") == null) 
      {
          return false;
      }
      RegisteredServiceProvider<main.java.me.avankziar.interfacehub.spigot.interfaces.PlayerTimes.class> rsp = 
                getServer().getServicesManager().getRegistration(PlayerTimes.class);
      playerTimes = rsp.getProvider();
      if(playerTimes == null)
      {
          return false;
      }
      return true;
  }

  public PlayerTimes getPlayerTimes()
  {
      return playerTimes;
  }
}
```

And that was it. Now you can call the getPlayerTimes() method from the instance of the Main class and have access to all methods.
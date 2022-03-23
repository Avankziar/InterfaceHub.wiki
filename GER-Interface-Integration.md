Da die Integration jedes Interfaces verschieden und doch immer gleich ist, folgt hier die Erklärung wie man dies bewerkstelligt:

# Provider
Der Provider, ist der eigentliche *zur Verfügung* stellende, also das Plugin, welches bspw. den Teleport über Server für alle anderen Plugins durchführt.<br>
Um als Provider etwas zu Verfügung zu stellen, geht man wie folgt vor:
```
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
    main.java.me.avankziar.ifh.spigot.teleport.Teleport.class,
    tpprovider,
    this,
    ServicePriority.Normal);
    log.info(pluginName + " detected InterfaceHub >>> Teleport.class is provided!");
}
```
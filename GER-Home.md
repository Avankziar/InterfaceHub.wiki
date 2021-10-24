# Beschreibung
InterfaceHub (kurz IFH) spinnt die Idee des bekannten Minecraft Plugins **Vault** weiter. Wo sich Vault nur auf Permission, Chat und Economy bezieht, möchte sich IFH auf verschiedenste Themengebiete der aktuellen Minecraft Plugins ausbreiten.

Dabei bleibt die Idee im Kern gleich. Es wird pro Themengebiet ein generallisiertes Interface zu Verfügung gestellt, welches vom Anbieter und Abnehmer implementiert werden. Der Anbieter füllt die Methoden mit seinem eigenen Code, worauf die Abnehmer alle zugreifen können.

Momentan sind die Anzahl der bereit gestellen Interfaces von IFH noch sehr überschaubar, jedoch sollen viele Themengebiete hier ihren Platz finden.

Erklärungen in Englisch sind in den jeweiligen Interfaces nachzulesen.

# Features
Momentane bereit gestellte Interface sind:
* [PlayerTimes](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/interfacehub/spigot/interfaces/PlayerTimes.java), alles was mit Spielerzeiten(gesamte, aktiv und inaktiv) zu tun hat.
* [MessageToBungee](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/interfacehub/spigot/interfaces/MessageToBungee.java), um Spieler Bungeecord übergreifend eine "normale" Nachricht zu senden.
* [BaseComponentToBungee](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/interfacehub/spigot/interfaces/BaseComponentToBungee.java), um Spieler BungeeCord übergreifende Click- und Hover Nachrichten zu senden. [Tutorial](https://github.com/Avankziar/InterfaceHub/wiki/GER-How-to-BaseComponentToBungee)

# Future Features
* Die alten System von Vault
* Guilden
* Partysystem
* Citybuild
* Bestimmte Minispiele
* ItemStack Generatoren
* Inventar GUIs
* Jobs
* Pets
* Vote
* Spezial Währungen

# Installation
## Provider
Als Anbieter muss man etwas mehr machen als der Abnehmer.
Bevor man in der Main Klasse es registriert, fügt man seinem Plugin als BuildPath IFH hinzu.
Danach erstellt man eine neue Klasse. In dem Beispiel ist es die PlayerTimesAPI.class.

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

Dies wird dann einen Fehler anmerken, dass man die Methoden implementieren soll. Das machen wir auch und füllen bei Zeiten diese Methoden mit dem eigenen Code aus.
Danach registriert man diese Klasse in der Main.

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

Und das war es auch. **Jedoch vergesst nicht InterfaceHub als Depend oder SoftDepend in eurer plugin.yml hinzuzufügen!**

## Consumer
Als Abnehmer ist es etwas einfacher.
In der Main Klasse erstellen wir uns eine Variable.
Dies ist ein Beispiel für das Interface **PlayerTimes**.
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
      if(playerTimes == null)
      {
          return false;
      }
      playerTimes = rsp.getProvider();
      return true;
  }

  public PlayerTimes getPlayerTimes()
  {
      return playerTimes;
  }
}
```

Falls das zu Verfügung stellende Plugin erst nach eurem geladen wird, kann man das auch in einer RunMethode aufrufen, damit es nicht null zurück gibt:
```
private void setupPlayerTimes() 
{
        if (Bukkit.getPluginManager().getPlugin("InterfaceHub") == null) 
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
		    RegisteredServiceProvider<main.java.me.avankziar.interfacehub.spigot.interfaces.PlayerTimes.class> rsp = 
                             getServer().getServicesManager().getRegistration(PlayerTimes.class);
		    if (rsp == null) 
		    {
                        i++;
		        return;
		    }
		    eco = rsp.getProvider();
		    cancel();
		}
	}.runTaskTimer(plugin, 20L, 20*2);
}
```

Und dass war es. Nun kann man über die Instanze der MainKlasse die Methode getPlayerTimes() aufrufen und hat dadurch Zugriff auf alle Methoden.
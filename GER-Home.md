# Beschreibung
InterfaceHub (kurz IFH) spinnt die Idee des bekannten Minecraft Plugins **Vault** weiter. Wo sich Vault nicht auf Permission, Chat und Economy bezieht, möchte sich IFH auf verschiedenste Themengebiete der aktuellen Minecraft Plugins ausbreiten.

Dabei bleibt die Idee im Kern gleich. Es wird pro Themengebiet ein generallisiertes Interface zu Verfügung gestellt, welches vom Anbieter und Abnehmer implementiert werden. Der Anbieter füllt die Methoden mit seinem eigenen Code, worauf die Abnehmer alle zugreifen können.

Momentan sind die Anzahl der bereit gestellen Interfaces von IFH noch sehr überschaubar, jedoch sollen viele Themengebiete hier ihren Platz finden.

# Features
Momentane bereit gestellte Interface sind:
* PlayerTimes, alles was mit Spielerzeiten(gesamte, aktiv und inaktiv) zu tun hat.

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
zuerst muss man in der Main Klasse wie bei Vault dies regestrieren.
```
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

## Consumer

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
* Custom Inventare
* Inventar GUIs
* Jobs
* Pets
* Vote
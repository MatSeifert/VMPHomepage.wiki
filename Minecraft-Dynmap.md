## Minecraft Dynmap
### Einbindung
Es wird [Mapcrafter](http://mapcrafter.org/index) verwendet, um die Multiplayer-Map unseres Minecraft Servers als interaktive Karte bereitzustellen. Installiert wird Mapcrafter wie in der [Anleitung](http://docs.mapcrafter.org/builds/stable/installation.html) erklärt.
Damit in regelmäßigen Abständen die Karte aktualisiert werden kann, sollte das Kommando `mapcrafter -c <my_render_conf>.conf` (mit entsprechenden [Optionen](http://docs.mapcrafter.org/builds/stable/using_mapcrafter.html#command-line-options)) als Cronjob eingerichtet werden.

### Konfiguration
Zum Konfigurieren von Mapcrafter kann die Datei **content/mapcrafter/conf/render.conf** nach [diesem Format](http://docs.mapcrafter.org/builds/stable/configuration.html) bearbeitet werden.
Bei einer Neukonfiguration sollten die bisherigen Map-Daten gelöscht werden, da sonst unerwünschte Fragmente auftreten können!

### Cronjob
Um die Map in regelmäßigen Abständen zu aktualisieren, bietet sich die Einrichtung eines Cronjobs an. Dieser kann das Rendern der Map zu einem bestimmten Zeitpunkt durchführen. Das kann einmal am Tag oder einmal in der Wocher oder alle 5 min (was ich nicht empfehlen würde) gestartet werden. 

Um einen neuen Cronjob anzulegen wird folgender Befehl aufgerufen:
```
crontab -e
```
Nun kann über das hinzufügen einer neuen Zeile ein neuer Job hinzugefügt.
```
0 5 * * * /usr/bin/mapcrafter -j 2 -b -c /home/vmpadmin/.mapcrafter/conf/render.conf 
```
Die Syntax ist unter [Ubuntuusers](https://wiki.ubuntuusers.de/cron) sehr gut erklärt.

Mit dieser Regel wird das Kommando zum Rendern der Minecraftmap jeden Tag um 5.00 Uhr ausgeführt.
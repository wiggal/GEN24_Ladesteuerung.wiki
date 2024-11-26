# Erläuterung der Konfigurationen der GEN24_Ladesteuerung:
(Ist im Aufbau)
## Allgemein:
Im Verzeichnis CONFIG werden alle nötigen config.ini mit `git` (siehe Installationsbeschreibung) ausgeliefert.  
Für die individuelle Konfiguration muss die jeweilige `config.ini` nach `config_priv.ini` kopiert werden, und darin alle Anpassungen gemacht werden.  
Die Konfigurationen werden in der Reihenfolge `config.ini` und `config_priv.ini` gelesen und die Variablen aus der individuellen `config_priv.ini` überschreiben die Einstellungen aus `config.ini`.
## Grundsätzliche Einstellungen in `default_priv.ini`:
```
[env]
filePathWeatherData = weatherData.json
; durch Einfacher_PHP_Webserver = 1 wird durch start_PythonScript.sh der einfache PHP_Webserver auf Port 2424 gestartet
; wenn Apache Webserver läuft Einfacher_PHP_Webserver = 0 setzen
Einfacher_PHP_Webserver = 0
; print_level 0=keine Ausgabe 1=Ausgabe 2=DEBUG Ausgabe
print_level = 1
```





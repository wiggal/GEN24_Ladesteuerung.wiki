## Dokumentation für Benutzer der Ladesteuerung:

[Aktuelle Benutzerdokumentation](https://wiggal.github.io/GEN24_Ladesteuerung/)

***
## Technische Dokumentation zur Ladesteuerung

## Schnittstellenbeschreibungen:  
* Informationen vom Wechselrichter lesen.  
  get_API() muss zu folgenden Indizes Werte als Dictionary liefern, wenn Werte nicht vorhanden, leeren String oder 0 liefern:  
 
````  
Version = 3.5.5-23199               # Firmwareversion
BattStatusProz = 76.0               # SOC Akku
aktuelleBatteriePower = 2339        # aktuelle Akkuleistung + ist entladen / - ist laden
BattganzeKapazWatt = 10284  
BattganzeLadeKapazWatt = 10240  
udc_mittel = 196  
BattKapaWatt_akt = 2468  
aktuelleEinspeisung = 21  
aktuellePVProduktion = 4178  
AC_Produktion = 53058431  
DC_Produktion = 55981586  
AC_to_DC = 37415  
Batterie_IN = 9193528  
Batterie_OUT = 8589579  
Netzverbrauch = 6666572  
Einspeisung = 28006592
````



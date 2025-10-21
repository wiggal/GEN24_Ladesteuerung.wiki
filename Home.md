## Dokumentation für Benutzer der Ladesteuerung:

[Aktuelle Benutzerdokumentation](https://wiggal.github.io/GEN24_Ladesteuerung/)

***
## Technische Dokumentation zur Ladesteuerung

## Schnittstellenbeschreibungen:  
* Informationen vom Wechselrichter lesen.  
  get_API() in FUNCTIONS/GEN24_API.py liefert zu folgenden Indizes Werte als Dictionary:  
  Eine Anbindung eines anderen Wechselrichters müsste dann als get_API() in FUNCTIONS/{WR-name)_API.py, dieselben Indizes liefern:
 
````  
Version = 3.5.5-23199               # Firmwareversion
BattStatusProz = 76.0               # SOC Akku
aktuelleBatteriePower = 2339        # aktuelle Akkuleistung + ist entladen / - ist laden
BattganzeKapazWatt = 10284          # Kapazität des Akkus
BattganzeLadeKapazWatt = 10240      # Ladekapazität des Akkus
udc_mittel = 196                    # Unterscheidung HVM = 50A und HVS = 25A zur Ermittlung der Ladekapazität mit GEN24
BattKapaWatt_akt = 2468             # Aktuell noch freie Kapazität im Akku
aktuelleEinspeisung = 21            # Aktuelle Einspeisung ins Netz + = Einspeisung, - ist Bezug
aktuellePVProduktion = 4178         # Aktuelle PV-Produktion
AC_Produktion = 53058431            # Zählerstand AC_Produktion des GEN24 in W/h
DC_Produktion = 55981586            # Zählerstand DC_Produktion des GEN24 in W/h
AC_to_DC = 37415                    # Zählerstand AC zu DC Wandlung des GEN24 in W/h
Batterie_IN = 9193528               # Zählerstand in den Akku in W/h
Batterie_OUT = 8589579              # Zählerstand aus dem Akku in W/h
Netzverbrauch = 6666572             # Zählerstand Netzbezug in W/h
Einspeisung = 28006592              # Zählerstand Einspeisung in W/h
````



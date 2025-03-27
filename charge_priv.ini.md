## Einstellungen zur Lade-, Entladesteuerung usw. in charge_priv.ini:

**`[Ladeberechnung]`  
Hier folgen alle Einstellungen, um die PV-Energie gesteuert mit der PV-Prognose in den Akku zu laden.**  

`FesteLadeleistung = -1`  
Wenn die Variable "FesteLadeleistung" größer/gleich "0" Watt ist, wird der Wert geschrieben, und der Akku wird immer mit der eingestellten Leistung geladen.  
FesteLadeleistung = -1, die Ladesteuerung erfolgt mit den aus der Prognose und den Einstellungen hier, errechneten Werten, dynamisch.

`BattVollUm = -4`  
Bis wann soll die Batterie voll sein:  
Ganze Zahl > 0 ist eine feste Stunde.  
Ganze Zahl <= 0 ist die Differenz zum Sonnenuntergang (= Prognosewert < 2% PV_Leistung_Watt).  






**will be continued ...............**
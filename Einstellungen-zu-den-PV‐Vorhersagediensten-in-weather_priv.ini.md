## Einstellungen zu den PV-Vorhersagediensten in `weather_priv.ini`:
**`[env]`  
Hier folgen einige grundlegende Einstellungen.**  
`MaximalPrognosebegrenzung = 0`  
Hier kann die Vorhersage auf lokale Gegebenheiten begrenzt werden, etwa eine Abschattung im Westen nach 15:00 Uhr.
Entweder mit dem höchsten Wert aus den letzten MaxProGrenz_Dayback, evtl. multipliziert mit dem Faktor MaxProGrenz_Faktor, oder mit einem durch scikit-learn, einem Machine Learning Programm in Python.  
; 0 = aus  
; 1 = ein: damit wird die Prognose auf den höchsten Wert je Stunde der Produktion der letzten MaxProGrenz_Dayback Tage begrenzt  
; 2 = ein: keinsten Wert aus Vorhersage oder Prognoseoptimierung mit scikit-learn (Machine Learning in Python), erforderliche Pakete installiern mit: pip install pandas numpy scikit-learn  
`MaxProGrenz_Faktor = 1`  
Hier wird der Faktor festgelegt, mit dem der ermittelte maximale Prognosewert multipliziert wird.  
`MaxProGrenz_Dayback = 35`  
Hier wird die Anzahl der letzten Tage festgelegt, die zur Ermittlung des maximalen Prognosewertes verwendet wird.  

**`[pv.strings]`  
Hier kann die Anzahl der Strings für bestimmte Wetterdienste auf zwei erhöht werden.**  
`anzahl = 1`  
Wenn ein zweites Feld mit anderer Ausrichtung vorhanden ist, hier Anzahl=2 eintragen und die Werte unter [forecast.solar2] und/oder [solcast.com2] eintragen.  

**`[forecast.solar] bzw. [forecast.solar2]`  
Hier die Werte eintragen, wenn die Prognose mit Solarprognose_WeatherData.py von www.solarprognose.de geholt werden soll.**  



**will be continued ...............**







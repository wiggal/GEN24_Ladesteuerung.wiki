\# TAB--\> EntladeSteuerung (Stand: 21.10.2024)

Unter "Feste Entladegrenze " kann die maximale Entladeleistung in  
Prozent der **WR-Entladeleistung** fest eingestellt werden.

In der Entladetabelle können Leistungen in KW zur Steuerung der
Akkuentladung eingetragen werden.  
**Kleinster funktionierender Wert ist 0.1(KW)**  
  
Je nach Eintrag in den Spalten "Verbrauchsgrenze Entladung" und "Feste
Entladegrenze"  
hat dies folgende Auswirkung:  
  

| Verbrauchsgrenze | Feste Grenze | Auswirkung                                                                                                                                       |
|------------------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| „leer“           | „leer“       | die Entladebegrenzung wird auf den Wert von "Feste Entladegrenze %" gesetzt.                                                                     |
| „leer“           | 0.8          | die Entladebegrenzung wird die ganze Stunde auf 0.8KW gesetzt.                                                                                   |
| 8.5              | „leer“       | die Entladebegrenzung wird auf (Verbrauch - 8.5)KW gesetzt, wenn der Verbrauch 8.5KW übersteigt, sonst auf den Wert von "Feste Entladegrenze %". |
| 8.5              | 0.8          | die Entladebegrenzung wird auf 0.8KW gesetzt, wenn der Verbrauch 8.5KW übersteig, sonst auf den Wert von "Feste Entladegrenze %".                |
| „leer“           | -0.8         | bei einem **negativen** Wert im Feld "Feste Grenze" erfolgt eine Zwangsladung mit den eingetragenen kW.                                          |

  
  
Eine Schreibdämpung kann in "WREntladeSchreibGrenze_Watt" definiert
werden.  

**ACHTUNG:** Die automatische Entladebegrenzung überschreibt die "Feste
Entladegrenze ".

  

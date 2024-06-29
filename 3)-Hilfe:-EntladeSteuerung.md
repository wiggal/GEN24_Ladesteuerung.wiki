<p>
<font style="font-size: 24pt"><b><span style="background: #2E64FE">TAB</span>--&gt; EntladeSteuerung</b></font></p>
<br>

<p>Unter "Feste Entladegrenze " kann die
maximale Entladeleistung in<br> den Schritten 0, 20, 40, 60, 80 oder 100
Prozent der WR-Leistung fest eingestellt werden.</p>
<p>In der Entladetabelle können Leistungen in KW zur Steuerung der Akkuentladung eingetragen werden.<br> 
<b>Kleinster funktionierender Wert ist 0.1(KW)</b><br>
<br>
Je nach Eintrag in den Spalten "Verbrauchsgrenze Entladung" und "Feste Entladegrenze"<br>
hat dies folgende Auswirkung:<br>
<br>
</p>
| Verbrauchsgrenze | Feste Grenze | Auswirkung |  
| --- | --- | --- |  
| „leer“ | „leer“ | die Entladebegrenzung wird auf den Wert von "Feste Entladegrenze %" gesetzt. |  
| „leer“ | 0.8 | die Entladebegrenzung wird die ganze Stunde auf 0.8KW gesetzt. |
| 8.5 | „leer“ | die Entladebegrenzung wird auf  (Verbrauch - 8.5)KW gesetzt, wenn der Verbrauch 8.5KW übersteigt, sonst  auf den Wert von "Feste Entladegrenze %". |
| 8.5 | 0.8 | die Entladebegrenzung wird auf 0.8KW  gesetzt, wenn der Verbrauch 8.5KW übersteig, sonst auf den Wert von  "Feste Entladegrenze %". |



<br><br>
Eine Schreibdämpung kann in "WREntladeSchreibGrenze_Watt" definiert werden.
<br>
<p><b>ACHTUNG:</b> Die automatische Entladebegrenzung überschreibt die "Feste Entladegrenze ".</p>

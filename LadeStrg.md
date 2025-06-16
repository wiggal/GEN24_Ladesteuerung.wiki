# TAB--> LadeSteuerung  
_(Stand: 28.05.2025)_

Im Dropdown unter **"Ladegrenze"** kann ausgewählt werden, wie die Hausakkuladung erfolgen soll:

| Option    | Beschreibung                                                                                             |
|-----------|--------------------------------------------------------------------------------------------------------|
| Auto      | Automatische Ladesteuerung nach Prognose                                                               |
| Slider    | Batterieladung erfolgt mit der im Slider eingestellten Prozentzahl der **"maximalen Ladeleistung"** des GEN24.  
<br>Es kann sein, dass der Akku die maximale Ladeleistung **nicht** unterstützt.                          |
| MaxLadung | Batterieladung erfolgt mit der in CONFIG/charge_priv.ini unter MaxLadung definierten Ladeleistung.     |

Beim Speichern werden nach Auswahl von **Slider** oder **MaxLadung**  
Gültigkeitsstunden abgefragt, nach deren Ablauf wird wieder **Auto** angewendet.

In der Prognosetabelle können in den Spalten **vier** und **fünf**  
PV-Leistungen in kW zur Reservierung eingetragen werden.

Die Leistungsreservierung wird dann bei der Ladungsplanung  
des Hausakkus berücksichtigt (wenn Ladegrenze = AUTO).

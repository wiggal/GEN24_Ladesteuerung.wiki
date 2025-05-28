# TAB--> LadeSteuerung
(Stand: 28.05.2025)


<p>Im Dropdown unter &quot;Ladegrenze&quot; kann ausgewählt
werden, wie die Hausakkuladung erfolgen soll: 
</p>
    <table>
    <tr>
    <td>
	<p>Auto</p>
    </td>
    <td>
    <p>Automatische Ladesteuerung nach Prognose </p>
    </td>
    </tr>
    <tr>
    <td>
	<p>Slider</p>
    </td>
    <td>
	<p>Batterieladung erfolgt mit der im Slider eingestellten Prozentzahl der <b>&quot;maximalen Ladeleistung&quot;</b> des GEN24.
	<br>Es kann sein, dass der Akku die maximalen Ladeleistung <b>&quot;nicht&quot;</b> unterstützt.</p>
    </td>
    </tr>
    <tr>
    <td>
	<p>MaxLadung</p>
    </td>
    <td>
    <p>Batterieladung erfolgt mit der in CONFIG/charge_priv.ini unter MaxLadung definierten Ladeleistung.</p>
    </td>
    </tr>
    </table>
<p>Beim Speichern werden nach Auswahl von <b>Slider</b>
oder <b>MaxLadung</b><br/> Gültigkeitsstunden abgefragt, 
nach deren Ablauf wird wieder <b>Auto</b> angewendet.<br/>
<p>In der Prognosetabelle können in den Spalten <b>vier</b>
und <b>fünf</b><br/> PV-Leistungen in KW zur Reservierung eingetragen
werden. <br/><br/>
Die Leistungsreservierung wird dann bei der Ladungsplanung<br/>
des Hausakkus berücksichtigt (wenn Ladegrenze = AUTO).</p>
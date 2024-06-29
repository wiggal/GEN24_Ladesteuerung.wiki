# Settings


<p><b>ACHTUNG:</b> Diese Einstellungen überschreiben, außer beim Punkt 'unverändert lassen', die Aufrufparameter (z.B. vom Cronjob)!
<br/>
<br/>
<table>
<tr> <th>Ladesteuerung</th><th>Erläuterung</th> </tr>
<tr> <td><b>unverändert lassen </b></td>  <td>Die Skripte laufen mit den Parametern, mit denen die aufgerufen wurden (z.B.: logging, schreiben). Die Settings haben keinen Einfluss auf die Programmsteuerung</td> </tr>
<tr> <td><b>AUS</b></td>  <td>Die Skripte werden beendet, und die bisherigen Steuerungswerte werden deaktiviert.</td> </tr>
<tr> <td><b>NUR Analyse in Crontab.log</b></td><td>Die Skripte berechnen die Ladewerte, und geben die Ergebnisse nur in die Crontab.log aus.</td> </tr>
<tr> <td><b>NUR Logging</b></td><td>Die Skripte führen nur das Logging für die Diagramme durch (wie mit dem Parameter 'logging').</td> </tr>
<tr> <td><b>WR-Steuerung und Logging</b></td><td>Die Skripte schreiben die berechneten Ladewerte auf den WR und machen das Logging (wie mit dem Parameter 'schreiben').</td> </tr>
</table>

<br/><br/>
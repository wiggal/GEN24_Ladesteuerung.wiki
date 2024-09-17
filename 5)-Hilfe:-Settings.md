# TAB--> Settings
(Stand: 09.08.2024)
<br>

<p><b>ACHTUNG:</b> Diese Einstellungen überschreiben, außer beim Punkt 'unverändert lassen', die Aufrufparameter (z.B. vom Cronjob)!
<br>
<br>
</p>


<table>
<tr style="font-size:150%" > <th colspan="2">Ladesteuerung</th><th>Erläuterung</th> </tr>
<tr> <td colspan="2"><b>WebUI-Settings ausschalten</b></td>  <td>Die Skripte laufen mit den Parametern, mit denen die aufgerufen wurden (z.B.: logging, schreiben). Die Settings haben keinen Einfluss auf die Programmsteuerung</td> </tr>
<tr> <td colspan="2"><b>Ladesteuerung AUS (WR-Settings löschen)</b></td>  <td>Die Skripte werden beendet, und die bisherigen Werte der Wechselrichtersteuerung werden <b>gelöscht</b>.</td> </tr>
<tr> <td colspan="2"><b>Ladesteuerung AUS (WR-Settings belassen)</b></td>  <td>Die Skripte werden beendet, und die bisherigen Werte der Wechselrichtersteuerung werden <b>belassen</b>.</td> </tr>
<tr> <td colspan="2"><b>Nur Analyse in Crontab.log</b></td><td>Die Skripte berechnen die Steuerungswerte, und schreiben sie in die Crontab.log. Am Wechselrichter wird nichts geschrieben</td> </tr>
<tr> <td colspan="2"><b>Ladesteuerung nach folgenden Optionen:</b></td><td>Die Skripte laufen mit den nachfolgend ausgewählten Optionen.</td> </tr>
<tr> <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
<td><b>Logging</b></td><td>Das Logging wird geschrieben.</td> </tr>
<tr> <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
<td><b>Ladesteuerung</b></td><td>Die Ladesteuerung wird oberhalb der Schreibgrenzen geschrieben.</td> </tr>
<tr> <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
<td><b>Entladesteuerung</b></td><td>Die Entladesteuerung wird oberhalb der Schreibgrenzen geschrieben.</td> </tr>
<tr> <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
<td><b>Eigenverbrauchs-Optimierung</b></td><td>Die Eigenverbrauchs-Optimierung wird oberhalb der Schreibgrenzen geschrieben.</td> </tr>
<tr> <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
<td><b>Notstromreserve</b></td><td>Die Notstrom Reservekapazität wird oberhalb der Schreibgrenzen geschrieben.</td> </tr>
</table>

</center>

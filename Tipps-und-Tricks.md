Hier entsteht eine Sammlung von Fehlern, die bei der Installation aufgetreten sind:

***
### Tipp 1:
@modezz:
- **Fehler**:  
hello, also bei mir zickte numpy rum:
"ImportError: libcblas.so.3: cannot open shared object file: No such file or directory"  
- **Lösung**:  
sudo apt install libatlas3-base libgfortran5  

***
### Tipp 2:
- **Fehler**:  
Die Linie für den Gesamtverbrauch im Tagesverbrauch ist stark gezackt, und geht häufig auf Null.  
- **Ursache**:  
Der Wechselrichter stellt seine Daten für Produktion und Batteriespeicher nur zu vollen 5 Minuten bereit.  
Der Smartmeter stellt die Daten aber laufend bereit.  
Wird das Logging zu vollen 5 Minuten ausgeführt, kann es vorkommen, dass der WR die Daten noch nicht bereit gestellt hat.  
Werden nun die Daten verknüpft um das Diagramm zu erzeugen, kommt es zu inkonsistenten Datenpunkten.  
- **Lösung**:  
Das Skript zum Logging (SymoGen24Controller2.py) immer eine Minute nach den vollen 5 Minuten ausführen.
Dadurch hat der WR eine Minute Zeit die Daten bereit zu stellen, und die Datenpunkte passen.
Crontabbeispiel:  
1-56/5 * * * * /home/GEN24/start_PythonScript.sh SymoGen24Controller2.py schreiben  


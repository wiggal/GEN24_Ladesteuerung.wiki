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
Zeitversatz in Prognosedaten von solarprognose.de

- **Lösung**:  
Bei solarprognose.de darf unter Benutzereinstellungen der Punkt `Verwende die Benutzerzeitzone in der API` **NICHT** angehackt werden, sonst hat man bei den Prognosen eine Zeitversatz von einer Stunde (bei Sommerzeit zwei Stunden).
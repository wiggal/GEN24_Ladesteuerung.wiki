Hier entsteht eine Sammlung von Fehlern, die bei der Installation aufgetreten sind:

***
### Tipp (17.11.2024):
- **Fehler**:  
Bei der Installation der Pythonpakete mit z.B. `sudo pip install pytz` tritt folgender Fehler auf:
```
error: externally-managed-environment
× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz, where xyz is the package you are trying to
    install.
..............
```

- **Lösung**:  
`sudo pip install pytz --break-system-packages`

***
### Tipp:
@modezz:
- **Fehler**:  
hello, also bei mir zickte numpy rum:
"ImportError: libcblas.so.3: cannot open shared object file: No such file or directory"  
- **Lösung**:  
sudo apt install libatlas3-base libgfortran5  

***
### Tipp:
- **Fehler**:  
Zeitversatz in Prognosedaten von solarprognose.de

- **Lösung**:  
Bei solarprognose.de darf unter Benutzereinstellungen der Punkt `Verwende die Benutzerzeitzone in der API` **NICHT** angehackt werden, sonst hat man bei den Prognosen eine Zeitversatz von einer Stunde (bei Sommerzeit zwei Stunden).
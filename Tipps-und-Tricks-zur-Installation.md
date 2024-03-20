Hier entsteht eine Sammlung von Fehlern, die bei der Installation aufgetreten sind:

***
@modezz:
- Fehler:
hello, also bei mir zickte numpy rum:
"ImportError: libcblas.so.3: cannot open shared object file: No such file or directory"  
- Lösung: sudo apt install libatlas3-base libgfortran5

***
- Fehler:
Die Linie für den Gesamtverbrauch im Tagesverbrauch ist stark gezakt, und geht häufig auf Null.
- Ursache:
Der Wechselrichter stellt seine Daten für Produktion und Batteriespeicher nur zu vollen 5 Minuten bereit.
Der Smartmeter stellt die Daten aber laufend bereit. 
Wird nun 
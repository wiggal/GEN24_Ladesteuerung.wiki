# Dynamischen Strompreis zum Laden des Akkus, bzw. Entladestopps verwenden.

- Durch einen negativen Eintrag in die Spalte Feste Entladegrenze(KW) in der Tabelle ENTLadeStrg wird eine Zwangsladung für diese Stunde mit der eingetragenen Leistung in Kilowatt veranlasst. Der Eintrag kann auch manuell erfolgen. Der Parameter [Entladung] -> Batterieentlandung_steuern = 1 muss in der CONFIG/charge_priv.ini gesetzt sein. Die Zwangslandung wird dann durch http_SymoGen24Controller2.py auf den GEN24 geschrieben.

- Das Tool DynamicPriceCheck.py trägt die erforderlichen Zwangsladungen automatisch ein.
Der Aufruf `start_PythonScript.sh DynamicPriceCheck.py schreiben` erfolgt entweder manuell, oder immer kurz vor einer vollen Stunde. Ohne den Parameter schreiben erfolgt nur eine Analyse, und es wird nichts in die Tabelle ENTLadeStrg geschrieben.
  - Als Erstes prüft DynamicPriceCheck.py, ob in CONFIG/Prog_Steuerung.sqlite kein Lastprofil vorhanden ist, oder ob es älter ist als zwei Wochen. Wenn ja, erzeugt es aus den Daten der Loggingdatenbank PV_Daten.sqlite (es müssen mindestens Daten von sieben Tage vorhanden sein) ein Lastprofil, und speichert es in CONFIG/Prog_Steuerung.sqlite.
  - Parameter für die Zwangsladung werden in der CONFIG/dynprice_priv.ini gesetzt.
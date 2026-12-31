# Teststatus – Caravan Navigator 0.2.0
- ARM/Thumb-2-WinCE Build und PE-/Importprüfung: bestanden.
- SPAppstore-Index, Manifest, Größe, SHA-256, ZIP-Integrität: bestanden.
- JavaScript-Tests: bisherige Routing-Fixtures sowie GPS-Skalierung, Reihenfolge, ungültige Werte, negative Koordinaten und Startpunkt: bestanden.
- Qt6-Desktop-UI: bestehende Profil-, Demo-, Verbindungs- und HMI-Funktionen; zusätzlich GPS-Abruf mit simulierten Daten, bewusste Positionsbestätigung, korrekte Startkoordinaten, Freigabeverlust und Abbruch: bestanden.
- Signal Explorer 0.2.1: Fahrzeugtest des GNSS-Empfangs mit bestätigter Koordinatenumrechnung; 31 Datensätze in 15 Sekunden, etwa 2 Hz, Stop und Abmeldung erfolgreich. Keine privaten Koordinaten enthalten.
- Offen: Caravan Navigator 0.2.0 auf echter IHU testen, inklusive Vollbild, nativer GNSS-Aufruf, HMI-Freigabeverlust, reale HERE-Anfrage/TLS und Routenbild. Die Desktop-Simulation beweist keine native Laufzeitkompatibilität und keinen GNSS-Fix.
- Keine Firmwareänderungen, Fahrzeugsteuerbefehle oder kontinuierliche GPS-Navigation. Nur im sicher abgestellten Fahrzeug testen.

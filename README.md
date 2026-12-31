# Caravan Navigator – SPA / Sensus IHU 3.2
Version 0.2.0 · Paket-ID 0x000000EA · private, nichtkommerzielle Test-App

Eigenständige native ARM/WinCE-App für das Sensus-Hochformat. Kein Android Auto,
keine zusätzliche Hardware, kein Hintergrunddienst und keine Änderung einer
Volvo-Firmware, Kamera, CAN- oder Diagnosefunktion.

## Neu in Version 0.2.0 – GPS als Startpunkt
- Nativer, ausschließlich lesender GNSS-Empfangstest im Stand, maximal 15 Sekunden und einmal pro App-Start. Die in Signal Explorer am Fahrzeug bestätigte Koordinatenumrechnung (Längengrad und Breitengrad jeweils durch 3.600.000) wird übernommen.
- Nur eine frische, plausible Stichprobe mit erfolgreichem Stop und Abmeldung wird als Startpunkt angeboten. Rohwerte für Satelliten und GPS-Zeit sind keine bestätigte Fix-Qualität.
- GPS als Start → GPS-Position abrufen → Position mit eigener Standortanzeige abgleichen → Position stimmt. Die Bestätigung ist innerhalb von 60 Sekunden erforderlich. Danach ist der Startpunkt eine statische Momentaufnahme.
- Für den GPS-Test selbst ist kein Internet erforderlich; erst bei bewusst gestarteter Online-Routenberechnung wird der bestätigte Startpunkt an HERE übertragen. Keine GPS-Protokollierung.
- Beim Verlassen der Stand-/HMI-Freigabe wird der GPS-Startpunkt verworfen. Keine Live-Navigation, kein GPS-Tacho, keine automatische Routenänderung.
- Unveränderte Paket-ID 0x000000EA; bestehendes Repository aktualisieren. Version 0.1.0 bleibt im Index verfügbar.

## Bestehende Funktionen
- Routenplanung für **Pkw mit einem Anhänger** über HERE Routing API v8
  (transportMode=car, vehicle[trailerCount]=1). Start und Ziel über
  HERE Geocoding suchen und einen Treffer bewusst auswählen.
- Die vom Nutzer bestätigten Gesamtmaße (cm), tatsächliches und zulässiges
  Gesamtgewicht (kg) sowie die Geschwindigkeitsobergrenze (m/s) werden als
  Fahrzeugparameter an HERE gesendet. Die Daten müssen für das eigene
  Gespann erfasst werden; die Beispielwerte sind keine Herstellerangaben.
  Bei Zwischenschritten konservativ aufrunden. Alle Angaben mit Fahrzeugpapieren,
  Beladung und tatsächlichen Abmessungen abgleichen.
- Auswahl der Planungsgrenze 80/100 km/h; das ist keine Auskunft über
  zulässige Geschwindigkeit. Straßen- und landesspezifische Regeln gelten.
- Maut, Fähren und unbefestigte Straßen möglichst vermeiden. HERE-Hinweise
  der Art critical oder violated... führen zur Ablehnung der Route; andere
  Hinweise werden separat angezeigt. Kein automatischer PKW-Ersatz ohne Anhänger.
- Streckenlänge, geschätzte Fahrtdauer, Ankunft bei Abfahrt jetzt und Dieselbedarf
  (Verbrauch initial 11,5 l/100 km). Ohne Pausen-/Tankstoppplanung.
- HERE Map Image API liefert ein statisches Straßenkartenbild mit Routenoverlay
  und eigenem Anbieter-Copyright. Bei mehr als 300 Stützpunkten wird die
  Übersichtslinie für die Bildanfrage vereinfacht; die Kartenansicht ist
  **nur eine Übersicht**. Bei Kartenfehlern zeigt die App ausschließlich eine
  deutlich beschriftete schematische Routenlinie, keine vermeintliche Karte.
- Abbiegeliste zur Streckenvorbereitung (keine Echtzeitführung).
- Offline-Demo ohne Schlüssel, ohne Internet; Daten und Linie sind fiktiv.
- Eingabefelder und eigene Touch-Tastatur mit Groß-/Kleinschreibung.
  Kein Schlüssel eingebettet, kein Zugriff auf ein persönliches Konto. Start/Ziel, Gespannwerte und Karte werden bei der
  jeweiligen Anfrage an HERE übertragen. Der Schlüssel bleibt für die
  laufende App-Sitzung im RAM, wird nicht ins Repo geschrieben. OS-/Netzwerk-
  Caches sind außerhalb der Kontrolle der App. Nicht im öffentlichen GitHub-Repo
  veröffentlichen. Auch das Profil ist in 0.1 noch nicht dauerhaft gespeichert.

**Nur im sicher abgestellten Fahrzeug einsetzen und testen.**
Der manuelle Startdialog prüft keine Fahrstufe oder Geschwindigkeit. Beim
Verlust der HMI-Freigabe/Qt-Fokus werden Eingaben gesperrt, laufende
JSON-Anfragen abgebrochen und die Stand-Bestätigung zurückgesetzt.
Dies ist keine geprüfte Navigation. Es gibt keine Sprachanweisungen, kein automatisches Neuberechnen oder Gespannerkennen. HERE-Gespannparameter garantieren keine Erkennung sämtlicher Anhängerbeschränkungen.
Kartendaten und Einschränkungen können fehlen oder falsch sein; tatsächliche
Verkehrsschilder und Durchfahrtbeschränkungen sind ausschlaggebend.
Die App umgeht keine Fahrverriegelungen. Keine Nutzung während der Fahrt.

## Update und Testinstallation
1. Im Homebrew Store das bestehende Repository `kevin2216v-debug/spa-caravan-navigator` aktualisieren (Refresh).
2. Caravan Navigator 0.2.0 (IHU 3.2, Paket-ID 0x000000EA) auswählen und aktualisieren.
3. Im sicher abgestellten Fahrzeug öffnen, HMI-Freigabe bestätigen und zunächst Offline-Demo prüfen.
4. GPS als Start auswählen, Abruf starten und angezeigte Position überprüfen. Nur bei Übereinstimmung bestätigen.
5. Bei Fehlern nicht weiter testen; bei normal bedienbarer IHU über Homebrew deinstallieren. 0.1.0 bleibt als vorherige Version verfügbar.

Repository-Validator:
```bash
python src/repo-tool.py check /pfad/zum/repo
```

## Echte Online-Planung testen
1. Auf https://platform.here.com/ ein eigenes HERE-Konto/Projekt anlegen,
   eine App registrieren und unter Credentials einen API Key erzeugen.
   Im Konto prüfen, ob Geocoding & Search API, Routing API v8 und Map Image API v3
   verfügbar sind und welche Limits, Kosten und Nutzungsbedingungen gelten.
2. Sensus mit Smartphone-Hotspot verbinden; Datum/Uhrzeit müssen stimmen.
3. App → Verbindung → Eingeben → Schlüssel eintippen → Übernehmen.
4. "HTTPS-Verbindung testen" (feste Geocoding-Testanfrage Berlin).
   Falls fehlgeschlagen: Fehlermeldung notieren, ohne Schlüssel zu teilen.
   HTTP 401/403: Key/API-Freigaben; 429: Limit; 0/Timeout: Verbindungs-/TLS-Problem.
   Keine TLS- oder Zertifikatsprüfung umgehen, keine unsicheren HTTP-Endpunkte.
5. Profil bestätigen. Start/Ziel jeweils eintippen, Suchergebnis auswählen.
   Route berechnen. Geocoding, Routing und Kartenbild können getrennt
   fehlschlagen. Auch bei sichtbarer Kartenlinie nur Routenübersicht nutzen.

## Technische Quellen
- https://docs.here.com/routing/docs/routing-v8-vehicle-properties
- https://docs.here.com/routing/docs/routing-v8-speed-cap
- https://docs.here.com/routing/docs/routing-v8-notice
- https://docs.here.com/routing/docs/routing-v8-instructions-display
- https://docs.here.com/geocoding-and-search/docs/geocode
- https://docs.here.com/map-rendering/docs/routing-tutorial
- https://docs.here.com/map-rendering/docs/copyright-notice
- HERE Nutzungsbedingungen und Hinweise: https://legal.here.com/
- Homebrew: https://github.com/aaayd/SPAppstore

## Prüfstand / Einschränkungen
Siehe TESTSTATUS.md. Native ARM/WinCE-Buildprüfung, Paketprüfung, JavaScript- und Qt6-Desktop-Tests sind bestanden. Die GPS-Umrechnung wurde am Fahrzeug bereits mit Signal Explorer abgeglichen; die Integration in Caravan Navigator selbst ist noch nicht am Fahrzeug getestet. Kein Live-HERE-Test durchgeführt. Die Homebrew-Basis ist inoffiziell. Es sind keine proprietären Volvo-/Qt-Bibliotheken beigelegt.

## Quellcode bauen
Python 3, ziglang, Pillow erforderlich:
```
python src/build.py
node src/test_logic.js
```
Optional UI-Test mit PySide6 (Qt6):
```
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software python src/test_ui.py
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software python src/test_gps_ui.py
```

Lizenz und Herkunft: LICENSE.md, LICENSE-OpenIHU.txt, src/THIRD-PARTY-upstream.md.

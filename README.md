# Caravan Navigator – SPA / Sensus IHU 3.2
Version 0.1.0 · Paket-ID 0x000000EA · private, nichtkommerzielle Test-App

Eigenständige native ARM/WinCE-App für das Sensus-Hochformat. Kein Android Auto,
keine zusätzliche Hardware, kein Hintergrunddienst und keine Änderung einer
Volvo-Firmware, Kamera, CAN- oder Diagnosefunktion.

## Das ist Version 0.1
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
  Kein Schlüssel eingebettet, kein Zugriff auf Fahrzeugstandort oder
  persönliches Konto. Start/Ziel, Gespannwerte und Karte werden bei der
  jeweiligen Anfrage an HERE übertragen. Der Schlüssel bleibt für die
  laufende App-Sitzung im RAM, wird nicht ins Repo geschrieben. OS-/Netzwerk-
  Caches sind außerhalb der Kontrolle der App. Nicht im öffentlichen GitHub-Repo
  veröffentlichen. Auch das Profil ist in 0.1 noch nicht dauerhaft gespeichert.

**Nur im sicher abgestellten Fahrzeug einsetzen und testen.**
Der manuelle Startdialog prüft keine Fahrstufe oder Geschwindigkeit. Beim
Verlust der HMI-Freigabe/Qt-Fokus werden Eingaben gesperrt, laufende
JSON-Anfragen abgebrochen und die Stand-Bestätigung zurückgesetzt.
Dies ist keine geprüfte Navigation. Es gibt noch keine Fahrzeug-GPS-Position,
keine Sprachanweisungen, kein automatisches Neuberechnen oder Gespannerkennen.
Kartendaten und Einschränkungen können fehlen oder falsch sein; tatsächliche
Verkehrsschilder und Durchfahrtbeschränkungen sind ausschlaggebend.
Die App umgeht keine Fahrverriegelungen. Keine Nutzung während der Fahrt.

## Installation als neues Homebrew-Repository (empfohlen)
1. Dieses äußere ZIP entpacken; ein neues GitHub-Repository
   z. B. `spa-caravan-navigator` anlegen (aus dem Sensus erreichbar).
2. Im Hauptverzeichnis dieses Repos die entpackte `spappstore.json`
   sowie den Ordner `packages/` mit `0x000000EA-0.1.0.zip` hochladen.
   Das innere ZIP nicht entpacken oder neu packen. README, Lizenzdateien
   und Quellcode optional mit hochladen; Lizenzbedingungen beachten.
3. Homebrew → Repositories → Add repository →
   `DEIN-GITHUB-NAME/spa-caravan-navigator` → Refresh.
4. Überprüfen: Caravan Navigator 0.1.0, IHU 3.2, Paket-ID 0x000000EA.
   Die ID wurde bewusst von bisherigen E7/E8/E9 unterschieden, aber nicht
   gegen sämtliche installierten oder fremden Repositories geprüft.
   Bei Kollision keinesfalls installieren.
5. Installieren, im Sensus-Appmenü öffnen, Vollbild auswählen und nur im
   sicher abgestellten Fahrzeug die Freigabe bestätigen.
6. Zunächst "Offline-Demo" testen (auch ohne Hotspot), Profil und
   Touch-Tastatur prüfen. Bei Problemen nicht erneut starten. Sofern die
   IHU normal bedienbar bleibt, über Homebrew deinstallieren.

Das vorhandene R-Design-Repository bleibt unangetastet. Möchtest du alles im
gleichen Repo bündeln, kopiere nur das innere App-ZIP in dessen `packages/`
und füge den einzelnen App-Eintrag aus der beiliegenden Indexdatei zur **bestehenden**
apps-Liste hinzu. Bestehende Indexdatei nicht ersetzen. Vor Veröffentlichung
ID-Kollisionen prüfen und vorhandenen Index sichern.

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
- Native ARM/Thumb-2-WinCE-Build und PE-/Importprüfung: bestanden.
- SPAppstore repo-tool check (Manifest, Größe, Paket-Hash): bestanden.
- JavaScript-Tests mit künstlichen Antwort-Fixtures: Parameter für Pkw+Anhänger,
  gültige/ungültige Profile, Geocoding, Polyline-Kodierung/Decoding,
  Map-URL, fehlende Route, kritische Hinweise und Kraftstoffformel: bestanden.
- Qt 5.15 QML-Modell/Imports: bestanden.
- Qt6 Desktop-Render und Touch-Test: Freigabe, Profil ändern/bestätigen,
  Offline-Demo, Abbiegeliste, Verbindung, Schlüssel-Eingabe, HMI-Freigabeverlust:
  bestanden. Die beigelegten Bilder sind echte Desktop-Test-Screenshots.
- Kein echter HERE API Key vorhanden: Live-API- und Kartentest nicht durchgeführt.
  Keine Geräteprüfung an der originalen Qt-5.1-Sensus-IHU. Ob TLS, Speicher,
  Touch und Vollbild auf dem XC60 laufen, muss im Fahrzeug geprüft werden.
- Die Homebrew-Basis selbst ist inoffiziell, Installation geschieht auf
  eigenes Risiko. Keine Volvo-/Qt-Proprietärbibliotheken enthalten.

## Quellcode bauen
Python 3, ziglang, Pillow erforderlich:
```
python src/build.py
node src/test_logic.js
```
Optional UI-Test mit PySide6 (Qt6):
```
QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software python src/test_ui.py
```

Lizenz und Herkunft: LICENSE.md, LICENSE-OpenIHU.txt, src/THIRD-PARTY-upstream.md.

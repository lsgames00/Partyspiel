# Partyspiel: technisches Grundgerüst

## Starten (Node 18+)
    npm install
    npm start        # http://localhost:3000
    npm test         # automatischer Verbindungs- und Ablauftest

- Fernseher: "Spiel erstellen". Handys: QR-Code scannen. Dafür den Hauptbildschirm über die Netzwerkadresse des Rechners öffnen (z. B. http://192.168.x.x:3000), nicht über localhost.
- Spielleiter: auf dem Handy "Spielleiter werden", PIN steht in der Server-Konsole oder kommt aus `HOST_PIN`.
- Verbindungstest: `/test.html`
- Replit: Ordner importieren, `HOST_PIN` als Secret setzen, Run. GitHub: Ordner committen.
- Variablen: siehe `.env.example` (wird nicht automatisch geladen; Alternative: `node --env-file=.env server/index.js`, ab Node 20.6).
- Export (ohne Tokens): `curl -H "x-host-pin: PIN" http://localhost:3000/api/export`

## Struktur
    server/index.js    HTTP und Socket.IO, Berechtigungen
    server/rooms.js    Spielzustand, Rundenwechsel, Punkte, Einstellungen
    server/store.js    JSON-Speicher (data/db.json)
    server/games/      _base.js = Schnittstelle, je Minispiel eine Datei
    public/            app.js (Oberfläche), theme.css (Design), assets/
    test/e2e.js

## Fertig
Raumcode, QR, Link, Beitritt mit Charakter, Gastmodus, Wiederverbindung, Zuschauer und Aussetzen, Spielleitermenü, 14 Modul-Stubs mit Deaktivierung, gespeicherte Einstellungen, unterbrochene Abende, geschützter Export.

## Nur vorbereitet oder offen
- Minispiele haben keine Regeln; "Testeingabe" und "Nächste Runde (Test)" prüfen nur die Technik.
- Abstimmung, Glücksrad, Turnier fehlen; sie müssen `games.available()` nutzen.
- Zeitlimits, Rundenzahl, Lautstärken, Untertitel, Übergänge, Inhaltsfilter werden gespeichert, wirken aber noch nicht. Zeitlimits haben noch kein Eingabefeld. Schriftgröße und reduzierte Animationen wirken.
- Spielerprofile: nur Speichern beim Beitritt, noch keine Auswahl. Statistik und Rekorde: nur Punkte gespeicherter Profile bei "Spielabend beenden". Fragenhistorie, Inhaltspakete, Spielprofile: nur Speicherplatz. Kein Import.
- Keine Timer, keine Grafiken, kein Ton.
- Für öffentliches Hosting fehlen HTTPS-Vorgaben, Begrenzung neuer Räume und Aufräumen alter Räume.

## Nicht getestet
Echte Handys, Tablets, Fernseher, WLAN-Betrieb, QR-Scan mit Kamera, Replit, GitHub, viele Spieler gleichzeitig, Bildschirmsperre am Handy.

## Offene Entscheidungen
1. Quiz (entschieden, noch nicht programmiert): maximal 10 Punkte, schnellere richtige Antworten geben mehr, kein Schwierigkeitsbonus. Die ältere Regel 10/25/40 plus Zeitbonus gilt nicht mehr. Offen: genaue Punktestaffel nach Antwortzeit.
2. Was bedeutet der "zusätzliche Timer 10 Sekunden"? Die Auflösung?
3. Zu welchem der 14 Spiele gehört das Quiz?
4. Regeln aller 14 Minispiele.
5. In welche Spiele darf man schon zur nächsten Runde einsteigen? Derzeit: erst beim nächsten Spiel.
6. Darf ein Charakter doppelt gewählt werden? Derzeit: ja.
7. Weitere Charaktere (21 von ursprünglich 30 bekannt).

## Technische Annahmen (bitte prüfen)
Spielleiter meldet sich per PIN an; maximal 30 Spieler; "Runde neu starten" setzt die Punkte auf den Rundenbeginn zurück.

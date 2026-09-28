# 17 · Agenten-Schnittstelle (MCP) — Aufgabenplan

Status: `tasked` · Stand: 2026-09-28

Ebenen laufen in Reihenfolge. `[P]` heißt: innerhalb dieser Ebene unabhängig von den
anderen `[P]`-Aufgaben, darf parallel an einen Subagenten gehen. **Aufgaben ohne `[P]`
laufen in der angegebenen Reihenfolge; die `[P]`-Aufgaben einer Ebene starten erst, wenn
die Aufgaben ohne `[P]` davor erledigt sind.**

Nach jeder Ebene läuft die Verifikation. **Rot heißt anhalten.**

```bash
swift build 2>&1 | tail -20
swift test
MIKA_APPSTORE=1 swift build 2>&1 | tail -20    # beide Ausgaben müssen übersetzen
MIKA_APPSTORE=1 swift test
```

Ab Ebene 3 zusätzlich das Programmpaket, weil erst dort der Helfer eingebettet wird:

```bash
bash build.sh
codesign --verify --deep --strict "build/Mika+ScreenSnap.app"
codesign -d --entitlements - "build/Mika+ScreenSnap.app/Contents/Helpers/ScreenSnapMCP.app"
```

> **T01 und T02 stehen vor allem anderen.** Der Entwurf stützt sich an zwei Stellen auf
> Verhalten, das Apple nicht dokumentiert: ob die Sandbox für einen Unix-Socket im
> Gruppencontainer ein Netzwerk-Entitlement verlangt (TE-02), und wie sich eine
> Bildschirmsperre erkennen lässt (TE-10). Beides wird gemessen, bevor darauf gebaut wird —
> wie T01 in Feature 16.

## Ebene 1 · Fundament — Messungen, Build-Konfiguration, Einstellungen, Protokoll

- [ ] **T01** · Messung Socket im Gruppencontainer. Wegwerf-Paar außerhalb des Repos:
      eine sandboxed Mini-App lauscht an `agent.sock` im Container `CWJM4J4HFN.screensnap`,
      ein sandboxed Helfer-Paket mit eigener Bundle-Kennung verbindet sich, **gestartet aus
      dem Terminal**. Dabei die Sandbox-Meldungen mitlesen
      (`log stream --predicate 'subsystem == "com.apple.sandbox.reporting"'`). Festzustellen:
      (a) braucht App oder Helfer `network.server`/`network.client`, (b) erreicht ein
      **ad-hoc** signiertes Paket den Container, oder nur eines mit Developer-ID-Signatur,
      (c) erscheint eine Rückfrage, (d) kann der Sandbox-Helfer die App per
      `NSWorkspace.openApplication` ohne Aktivierung starten, (e) dieselben Punkte ohne
      Sandbox (DMG-Fall). Ergebnis als *Messprotokoll zu TE-02* in `design.md` —
      `Grundlage für T04, T05, T17, T25, T26, T27`
- [ ] **T02** · Messung Bildschirmsperre auf dem aktuellen macOS. **Braucht den Autor am
      Rechner**, weil der Bildschirm von Hand gesperrt wird. Festzustellen: steht
      `CGSSessionScreenIsLocked` im Sitzungswörterbuch, solange gesperrt ist; unter welcher
      Bundle-Kennung läuft der Bildschirmschoner; was liefert `SCScreenshotManager` während
      der Sperre (verzögert ausgelöste Aufnahme). Ergebnis als *Messprotokoll zu TE-10* in
      `design.md` — `Grundlage für T13`
- [ ] **T03** · `Package.swift`: Bibliothek `AgentProtocol` (`Shared/AgentProtocol/`) und
      ausführbares Ziel des Helfers (`Helper/`, Produktname `screensnap-mcp`), je mit
      Platzhalterdatei; das App-Ziel und das Testziel hängen an `AgentProtocol`, das Testziel
      zusätzlich am Helfer. Lässt sich ein Testziel nicht an zwei ausführbare Ziele hängen,
      ein eigenes Testziel für den Helfer. `CLAUDE.md`, Abschnitt *File Organization*, um die
      beiden Ordner ergänzen — `Grundlage für T07, T23, T24, T25`
- [ ] **T04** `[P]` · App-Gruppe `CWJM4J4HFN.screensnap` in
      `Resources/MikaScreenSnap.entitlements` und `Resources/MikaScreenSnap-AppStore.entitlements`.
      Netzwerk-Entitlements nur, wenn T01 ein Verbot gemessen hat — dann auch die Prüfung in
      `Tests/StoreAssetTests.swift` und die Store-Beschreibung neu bewerten, die „keine
      Netzwerkverbindung" zusagen. Zeile in der Entitlement-Tabelle von
      `features/16-app-store-auslieferung/design.md` nachtragen — `AK-55`
- [ ] **T05** `[P]` · Paketdateien des Helfers: `Resources/ScreenSnapMCP-Info.plist`
      (Kennung `lu.daumedia.screensnap.mcp`, `LSUIElement`, Version aus derselben Quelle wie
      die App), `Resources/ScreenSnapMCP.entitlements` (App-Gruppe) und
      `Resources/ScreenSnapMCP-AppStore.entitlements` (Sandbox, App-Gruppe) — `AK-55`
- [ ] **T06** `[P]` · `FrameStyle` als Wertetyp in `Sources/FrameStyle.swift`: Hintergrund,
      Innenabstand 0–256, Ecken 0–48, Schatten; Standardwerte; die sechs Verläufe mit den
      Werten aus `design.md`; kodierbar. In `AppPreferences` die Schlüssel
      `agentAccessEnabled` (Standard `false`) und `presentationFrameStyle`, beide in
      `ownedDefaultsKeys`, beide in `resetAllPreferences()`. Tests in
      `Tests/FrameStyleTests.swift`, die Rücksetzprüfung in `Tests/CaptureFilenameTests.swift`
      nachziehen — `AK-03, AK-04, AK-37, AK-38, AK-40`
- [ ] **T07** `[P]` · `AgentProtocol`: Anfrage und Antwort, die neun Operationen,
      Fehlerarten, Bildnutzlast; Zeilenrahmung mit Grenze 1 MB je Anfragezeile; gemeinsame
      Konstanten (Gruppenkennung, Datei- und Socketnamen); **alle Meldungen an den Agenten
      an einer Stelle**, im Wortlaut der Spec. Tests in `Tests/AgentProtocolTests.swift` —
      `AK-03, Grundlage für T17, T21, T25`

## Ebene 2 · Logik — Bausteine, rein und getestet

- [ ] **T08** `[P]` · `Sources/FrameRenderer.swift`: Hintergrund (transparent, Farbe,
      Verlauf), Bild mit runden Ecken, Schatten aus der Umrissform. Tests in
      `Tests/FrameRendererTests.swift`: Ausgabegröße = Bild + 2 × Abstand; Schattenpixel
      gleich bei hellem und dunklem Bildinhalt; transparente Ecken im Ergebnis —
      `AK-28, AK-37, AK-41, AK-45`
- [ ] **T09** `[P]` · `Sources/ImagePreview.swift`: Zielgröße mit längerer Kante ≤ 1600,
      nie vergrößert; Verkleinerung; PNG im Speicher. Tests in
      `Tests/ImagePreviewTests.swift` — `AK-20`
- [ ] **T10** `[P]` · `Sources/AgentAccess/AgentRequestValidator.swift`: Grenzen für
      Strichstärke {2, 4, 6}, HEX-Farbe, Rahmenwerte, Text ≤ 500 Zeichen, ≤ 50 Anmerkungen,
      Rechteck ≥ 4 × 4 Punkte; die genannte Bildgröße muss die der Vorschau oder des
      Originals sein; Umrechnung von oben links und aus der genannten Größe in den Bildraum
      der Anmerkungen; jede Ablehnung nennt Feld und erlaubte Werte. Tests in
      `Tests/AgentRequestValidatorTests.swift` — `AK-19, AK-24, AK-26, AK-29, AK-60, EC-05`
- [ ] **T11** `[P]` · Sichern ohne Kurzmeldung: meldungsfreie Variante der Speicherklammer in
      `SaveLocationStore` und des Schreibens in `AppPreferences`, mit Ergebnis statt Meldung
      (bestehende Aufrufer unverändert); JPEG-Kodierung legt Transparenz auf Weiß; im
      `ScreenshotHistoryManager` ein Eintrag für Agentenergebnisse, der immer eine **neue**
      Datei samt Vorschaubild schreibt, den Listeneintrag einfügt und `autoSaveEnabled` nicht
      beachtet. Tests in `Tests/HistoryLifecycleTests.swift` —
      `AK-30, AK-34, AK-44, AK-52`
- [ ] **T12** `[P]` · `Sources/AgentAccess/AgentRateLimiter.swift`: 30 in 60 Sekunden,
      gezählt beim Ausführen, Wartezeit in ganzen Sekunden aufgerundet. Tests in
      `Tests/AgentRateLimiterTests.swift` — `AK-46, EC-14`
- [ ] **T13** `[P]` · `Sources/AgentAccess/ScreenLockCheck.swift` nach dem Messprotokoll aus
      T02: Sperre, Bildschirmschoner, alle Displays im Ruhezustand, Sitzung nicht an der
      Konsole — zur Anfragezeit abgefragt, nicht über gespeicherte Benachrichtigungen —
      `AK-50`
- [ ] **T14** `[P]` · `Sources/AgentAccess/AgentCaptureStore.swift`: zehn Plätze, Kennung
      „c" + 8 Hexziffern, `original` unveränderlich, `composed` ersetzbar, unbekannte Kennung
      als eigener Fall. Tests in `Tests/AgentCaptureStoreTests.swift` —
      `AK-23, AK-27, AK-51, AK-53`
- [ ] **T15** `[P]` · `CaptureEngine` ohne Oberfläche: Aufnahme eines Displays, eines
      Ausschnitts und eines Fensters **ohne** `postCapture`; Displays nummeriert (links nach
      rechts, dann oben nach unten); Fenster einer App über `selectableWindows`, abgeglichen
      über angezeigten Namen ohne Groß-/Kleinschreibung oder Bundle-Kennung; Auskunft, ob eine
      genannte Fensterkennung minimiert oder in einem anderen Space liegt; abgeleitete
      Eigenschaft „Nutzer wählt gerade aus" über alle fünf Overlays. Die doppelten
      Controller-Verweise in `AppState` prüfen und, wo tot, entfernen. Reine Teile
      (Nummerierung, Namensabgleich) in `Tests/AgentWindowMatchTests.swift` —
      `AK-02, AK-13, AK-15, AK-16, AK-17, AK-18, AK-19, AK-22, AK-48, AK-49, EC-02, EC-03`
- [ ] **T16** `[P]` · `AnnotationStore`: `frameEnabled` (bei jedem Öffnen aus) und
      `frameStyle`; Einschalten des Rahmens setzt den Änderungsstand. Tests in
      `Tests/AnnotationTests.swift` — `AK-36, AK-42`

## Ebene 3 · Schnittstellen — Server, Prüfkette, Helfer, Paket

- [ ] **T17** `[P]` · `Sources/AgentAccess/AgentAccessServer.swift` und
      `AgentConnection.swift`: Socket im Gruppencontainer über die Systemfunktion, Rechte nur
      für den Benutzer; lauscht nur bei eingeschaltetem Schalter; veralteten Socket
      erkennen (erreichbar → andere Instanz bedient, nicht lauschen; sonst entfernen);
      Benutzerabgleich der Gegenstelle; höchstens acht Verbindungen; Anfragen je Verbindung
      der Reihe nach; beobachtbare Verbindungszahl und Zeit der letzten Agentenaufnahme;
      Fehlergrund für den Einstellungsabschnitt (Pfad zu lang, Sandbox). Tests in
      `Tests/AgentConnectionTests.swift` über ein Socket-Paar —
      `AK-09, AK-10, AK-11, AK-54, AK-55, EC-01`
- [ ] **T18** `[P]` · `Sources/AgentAccess/AgentMarkerFiles.swift`: Schaltermarkierung
      anlegen und entfernen, beim Start mit `agentAccessEnabled` abgleichen;
      Startmarkierung lesen, jünger als 30 s werten, immer löschen. Tests in
      `Tests/AgentMarkerFilesTests.swift` gegen einen temporären Ordner — `AK-03, AK-08`
- [ ] **T19** `[P]` · `Sources/AgentAccess/AgentCaptureService.swift`: `list_displays`,
      `list_windows`, `capture_window`, `capture_screen`, `capture_region` über die
      Bausteine aus T15; Ton nach `captureSoundEnabled`; Ablage in `AgentCaptureStore`;
      Vorschau nach T09; eine gemeinsame Meldung für „nicht gefunden / kein Fenster /
      ausgeschlossen"; weder Editor noch Aktivierung noch Zwischenablage —
      `AK-01, AK-02, AK-12, AK-13, AK-14, AK-15, AK-16, AK-17, AK-18, AK-19, AK-20, AK-21, AK-22, AK-48, AK-58, EC-02, EC-03, EC-05`
- [ ] **T20** `[P]` · `Sources/AgentAccess/AgentAnnotationBuilder.swift` und
      `AgentHistoryOperations.swift`: Anmerkungen aus Agentenangaben mit den Standardwerten
      der Einstellungen, immer auf `original`, Ergebnis ersetzt `composed`; Rahmen mit
      Standardwerten statt gemerkter; `save_capture` über T11 mit Pfad als `~`;
      `list_history` mit 20 je Seite; `open_history_image` nur über Namen der aktuellen
      Liste, symbolische Links ausgeschlossen; keine Zwischenablage. Tests in
      `Tests/AgentAnnotationBuilderTests.swift`: Pfeil vom Agenten und Pfeil aus dem Editor
      pixelgleich; zensierter Bereich nicht rekonstruierbar; Link wird abgewiesen —
      `AK-24, AK-25, AK-26, AK-27, AK-28, AK-30, AK-31, AK-32, AK-33, AK-34, AK-51, AK-57, AK-58, AK-59`
- [ ] **T21** · `Sources/AgentAccess/AgentRequestHandler.swift`: Prüfkette in der
      Reihenfolge aus `design.md` (Schalter, Sperre, Berechtigung, Eingaben, Warten bis 30 s,
      Grenze, Ausführen), Weiterleitung an T19 und T20, Fehler als Meldung aus T07;
      Kurzmeldung nur bei fehlender Berechtigung, höchstens eine je Minute; neue
      Protokollkategorie `agent` in `CaptureLog.swift`, die nur Art der Anfrage und Art des
      Fehlers schreibt. Tests in `Tests/AgentRequestHandlerTests.swift` mit Ersatzbausteinen:
      Reihenfolge der Kette, Zählung nach dem Warten, kein Inhalt im Protokolltext —
      `AK-03, AK-09, AK-29, AK-46, AK-47, AK-49, AK-50, AK-52, AK-56`
- [ ] **T22** · `MikaScreenSnapApp.swift`: Server und Prüfkette in `AppState` anlegen; beim
      Start lauschen, wenn der Schalter an ist; Umschalten startet und stoppt den Server und
      gleicht die Schaltermarkierung ab; eine frische Startmarkierung unterdrückt
      Ersteinrichtung und jedes Fenster; beim Beenden Socket entfernen —
      `AK-08, AK-09, AK-53`
- [ ] **T23** `[P]` · `Helper/StdioMCPServer.swift`: eine JSON-Nachricht je Zeile auf
      stdin/stdout, nichts anderes auf stdout; `initialize` mit Aushandlung (2025-11-25,
      2025-06-18, 2025-03-26), `notifications/initialized`, `ping`, `tools/list`,
      `tools/call`; jede andere Methode — auch `server/discover` — mit „Methode unbekannt";
      Ende bei geschlossener Eingabe. Tests in `Tests/MCPServerTests.swift` mit
      aufgezeichneten Abläufen, darunter der von Claude Code 2.1.283 — `AK-07`
- [ ] **T24** `[P]` · `Helper/ToolCatalog.swift`: die neun Werkzeuge mit Eingabeschema,
      Beschreibung (Ursprung oben links, Angabe der Bildgröße, Grenzen) und Hinweisen. Tests
      in `Tests/ToolCatalogTests.swift`: genau neun; keines löscht, benennt um oder
      überschreibt; keines trägt `destructiveHint` — `AK-24, AK-35`
- [ ] **T25** · `Helper/AppLink.swift` und `Helper/main.swift`: ohne Schaltermarkierung
      Meldung aus AK-03; Verbindung halten, alle 5 s neu verbinden; die App nur beim
      Werkzeugaufruf starten (Startmarkierung, ohne Aktivierung, verbinden bis 5 s);
      Meldungen für „nicht verfügbar" und „nicht gestartet"; Antworten der App als Bild- und
      Textblock, Fehler als Werkzeugfehler; keine Datei — `AK-01, AK-03, AK-07, AK-08, AK-09, AK-14, EC-15`
- [ ] **T26** `[P]` · DMG-Weg: `scripts/build.sh`, `scripts/notarize.sh` und
      `scripts/sign-local.sh` bauen das Helfer-Paket nach `Contents/Helpers/ScreenSnapMCP.app`
      und signieren es mit eigener Kennung und eigenen Entitlements **vor** der App, ohne
      `--deep`. Falls T01 zeigt, dass ad-hoc signierte Pakete den Gruppencontainer nicht
      erreichen: `build.sh` nimmt auf Wunsch eine Developer-ID-Identität für lokale Tests an —
      `Grundlage für AK-01, AK-07, AK-54`
- [ ] **T27** `[P]` · Store-Weg: Helfer-Ziel in `project.yml`, eingebettet nach
      `Contents/Helpers`; `scripts/build-appstore.sh` und `scripts/package-appstore.sh`
      signieren den Helfer mit den Store-Entitlements vor der App und prüfen dort Sandbox und
      App-Gruppe des Helfers — `Grundlage für AK-55 in der Store-Fassung`

## Ebene 4 · Oberfläche

Jede Oberfläche braucht ihre Zustände. Wer nur den gefüllten baut, baut die Hälfte.

- [ ] **T28** `[P]` · `Sources/Preferences/AgentAccessSection.swift`, eingefügt in
      `GeneralTabView` unter der Ausschlussliste: Schalter; Hinweistext aus AK-05, **immer**
      sichtbar; bei eingeschaltetem Schalter Befehl
      `claude mcp add --scope user mika-screensnap -- "<Pfad>"` und JSON-Eintrag mit
      *Copy*, Pfad aus dem laufenden Paket. Zustände: aus · an · Fehler „Agent access
      unavailable: <Grund>" aus T17 — `AK-04, AK-05, AK-06, AK-07`
- [ ] **T29** `[P]` · `MikaScreenSnapApp.swift`, Menüleiste: Markierung am Symbol zur
      Laufzeit gezeichnet, sichtbar bei eingeschaltetem Schalter und mindestens einer
      Verbindung; Menüeintrag „Agent connected — no captures yet" / „— last capture HH:mm:ss" /
      „Agents connected (n) — …". Zustände: kein Agent · einer · mehrere —
      `AK-10, AK-11, EC-01`
- [ ] **T30** `[P]` · `Sources/AnnotationBottomBar.swift` und neue
      `Sources/FrameControlsView.swift`: Schaltfläche *Frame* und Einstellfeld mit
      Hintergrund (transparent, sechs Farbvorgaben, freie Farbe, sechs Verläufe),
      Innenabstand, Ecken, Schatten; jede Änderung schreibt `presentationFrameStyle`.
      Zustände: Rahmen aus · an — `AK-37, AK-38, AK-39`
- [ ] **T31** `[P]` · `Sources/AnnotationCanvasView.swift`: Vorschau mit Hintergrund, Schatten
      und runden Ecken; Einpassung bezieht den Innenabstand ein; Anmerkungen auf die
      Bildfläche beschnitten; Werkzeuge bleiben im Bildkoordinatenraum — `AK-37, AK-43`
- [ ] **T32** · `Sources/AnnotationEditor.swift`: Rahmenzustand beim Öffnen aus den
      Einstellungen laden und an Leiste und Leinwand reichen; `finalImage()` setzt den Rahmen
      nach den Anmerkungen; `replaceAutoSavedIfNeeded` auch bei Rahmen ohne Anmerkungen;
      *Pin* nimmt bei Rahmen das Rahmenbild; `Escape` fragt bei Rahmen nach —
      `AK-36, AK-39, AK-41, AK-42, AK-43`
- [ ] **T33** `[P]` · `web/app/privacy/page.tsx`: Übergabe an einen verbundenen Agenten,
      standardmäßig aus, der Agent kann Bilder selbst aufbewahren, für alles Weitere ist sein
      Anbieter verantwortlich — `AK-61`

## Ebene 5 · Feinschliff — Randfälle, Texte, Dokumentation

- [ ] **T34** `[P]` · Randfälle der Aufnahme einzeln vorführen und nachziehen, in
      `AgentCaptureService.swift` und `AgentAnnotationBuilder.swift`: Display abgesteckt,
      volle Auflösung über der Bildgrenze des Agenten, eigene Fenster gegenüber einer zweiten
      Entwicklungsfassung, Ausschlussliste während der Sitzung geändert, Emoji und
      Rechts-nach-links-Text — `EC-04, EC-06, EC-07, EC-12, EC-13`
- [ ] **T35** `[P]` · Randfälle von Verlauf und Sichern in `AgentHistoryOperations.swift`:
      Bild gelöscht nach dem Auflisten, Datei ist kein Bild, zwei Sicherungen in derselben
      Millisekunde, Ordner nicht beschreibbar — `EC-08, EC-09, EC-10, EC-11`
- [ ] **T36** · Wortlaut: `Tests/AgentMessageWordingTests.swift` vergleicht jede Meldung an den
      Agenten aus T07 mit dem Wortlaut der Spec; Abweichungen in
      `Shared/AgentProtocol/` beheben — `AK-03, AK-46, AK-47, AK-48, AK-49, AK-50, AK-51, EC-02, EC-05, EC-09, EC-11, EC-15`
- [ ] **T37** `[P]` · Dokumentation nachführen: `docs/prd.md` (*Im Scope*, *Nicht im Scope*
      mit dem Rahmen als einziger Ausnahme, *Datenschutz*, OF-11 entschieden); in
      `features/B01-bildschirmaufnahme/spec.md` bei AK-18 der Verweis auf die Ausnahme aus
      17/AK-13; `CHANGELOG.md` — `Auflage aus dem Kopf von spec.md`
- [ ] **T38** `[P]` · Store-Paket: in `AppStore/APP_STORE_CONNECT.md` die Prüfungshinweise um
      die Übergabe an einen verbundenen Agenten ergänzen; in `AppStore/CHECKLISTE.md`
      festhalten, dass die Store-Fassung mit 17 erst nach Annahme der ersten Einreichung aus
      16 eingereicht wird — `Entscheidung OF-03, OF-04`

## Abdeckung

Durchgegangen Zeile für Zeile aus `spec.md`.

| AK | Aufgaben |
|---|---|
| AK-01 | T19, T25, T26 |
| AK-02 | T15, T19 |
| AK-03 | T06, T07, T18, T21, T25, T36 |
| AK-04 | T06, T28 |
| AK-05 | T28 |
| AK-06 | T28 |
| AK-07 | T23, T25, T26, T28 |
| AK-08 | T18, T22, T25 |
| AK-09 | T17, T21, T22, T25 |
| AK-10 | T17, T29 |
| AK-11 | T17, T29 |
| AK-12 | T19 |
| AK-13 | T15, T19 |
| AK-14 | T19, T25 |
| AK-15 | T15, T19 |
| AK-16 | T15, T19 |
| AK-17 | T15, T19 |
| AK-18 | T15, T19 |
| AK-19 | T10, T15, T19 |
| AK-20 | T09, T19 |
| AK-21 | T19 |
| AK-22 | T15, T19 |
| AK-23 | T14 |
| AK-24 | T10, T20, T24 |
| AK-25 | T20 |
| AK-26 | T10, T20 |
| AK-27 | T14, T20 |
| AK-28 | T08, T20 |
| AK-29 | T10, T21 |
| AK-30 | T11, T20 |
| AK-31 | T20 |
| AK-32 | T20 |
| AK-33 | T20 |
| AK-34 | T11, T20 |
| AK-35 | T24 |
| AK-36 | T16, T32 |
| AK-37 | T06, T08, T30, T31 |
| AK-38 | T06, T30 |
| AK-39 | T30, T32 |
| AK-40 | T06 |
| AK-41 | T08, T32 |
| AK-42 | T16, T32 |
| AK-43 | T31, T32 |
| AK-44 | T11 |
| AK-45 | T08 |
| AK-46 | T12, T21, T36 |
| AK-47 | T21, T36 |
| AK-48 | T15, T19, T36 |
| AK-49 | T15, T21, T36 |
| AK-50 | T13, T21, T36 |
| AK-51 | T14, T20, T36 |
| AK-52 | T11, T21 |
| AK-53 | T14, T22 |
| AK-54 | T17, T26 |
| AK-55 | T04, T05, T17, T27 |
| AK-56 | T21 |
| AK-57 | T20 |
| AK-58 | T19, T20 |
| AK-59 | T20 |
| AK-60 | T10 |
| AK-61 | T33 |

| EC | Aufgaben |
|---|---|
| EC-01 | T17, T29 |
| EC-02 | T15, T19, T36 |
| EC-03 | T15, T19 |
| EC-04 | T34 |
| EC-05 | T10, T19, T36 |
| EC-06 | T34 |
| EC-07 | T34 |
| EC-08 | T35 |
| EC-09 | T35, T36 |
| EC-10 | T35 |
| EC-11 | T35, T36 |
| EC-12 | T34 |
| EC-13 | T34 |
| EC-14 | T12 |
| EC-15 | T25, T36 |

**AK ohne Aufgabe:** keine.

**Aufgabe ohne AK:** T01, T02 (Messungen, Grundlage für T04, T05, T13, T17, T25–T27) —
zulässig. T03 (Paketstruktur, Grundlage für T07, T23–T25) — zulässig. T26, T27 (Build und
Signatur, ohne sie gibt es kein prüfbares Paket) — zulässig. T37 (Auflage aus dem Kopf von
`spec.md`: PRD und B01 nachführen) — zulässig. T38 (Umsetzung der Entscheidungen OF-03 und
OF-04) — zulässig.

## Parallelisierung

Welche Dateien die parallelen Aufgaben jeweils anfassen. Keine Datei kommt in zwei
`[P]`-Aufgaben derselben Ebene vor.

**Ebene 1** — nach T01, T02 und T03 laufen gleichzeitig:

| Aufgabe | Dateien |
|---|---|
| T04 | `Resources/MikaScreenSnap.entitlements`, `Resources/MikaScreenSnap-AppStore.entitlements`, `features/16-app-store-auslieferung/design.md`, gegebenenfalls `Tests/StoreAssetTests.swift` |
| T05 | `Resources/ScreenSnapMCP-Info.plist`, `Resources/ScreenSnapMCP.entitlements`, `Resources/ScreenSnapMCP-AppStore.entitlements` |
| T06 | `Sources/FrameStyle.swift`, `Sources/AppPreferences.swift`, `Tests/FrameStyleTests.swift`, `Tests/CaptureFilenameTests.swift` |
| T07 | `Shared/AgentProtocol/*`, `Tests/AgentProtocolTests.swift` |

T01 und T02 schreiben beide in `design.md` und laufen deshalb nacheinander.

**Ebene 2** — alle neun gleichzeitig:

| Aufgabe | Dateien |
|---|---|
| T08 | `Sources/FrameRenderer.swift`, `Tests/FrameRendererTests.swift` |
| T09 | `Sources/ImagePreview.swift`, `Tests/ImagePreviewTests.swift` |
| T10 | `Sources/AgentAccess/AgentRequestValidator.swift`, `Tests/AgentRequestValidatorTests.swift` |
| T11 | `Sources/SaveLocationStore.swift`, `Sources/AppPreferences.swift`, `Sources/ScreenshotHistoryManager.swift`, `Tests/HistoryLifecycleTests.swift` |
| T12 | `Sources/AgentAccess/AgentRateLimiter.swift`, `Tests/AgentRateLimiterTests.swift` |
| T13 | `Sources/AgentAccess/ScreenLockCheck.swift` |
| T14 | `Sources/AgentAccess/AgentCaptureStore.swift`, `Tests/AgentCaptureStoreTests.swift` |
| T15 | `Sources/CaptureEngine.swift`, `Sources/MikaScreenSnapApp.swift` (nur tote Verweise), `Tests/AgentWindowMatchTests.swift` |
| T16 | `Sources/AnnotationModels.swift`, `Tests/AnnotationTests.swift` |

**Ebene 3** — T17, T18, T19, T20, T23, T24, T26, T27 gleichzeitig; danach T21, dann T22;
T25 nach T23 und T24:

| Aufgabe | Dateien |
|---|---|
| T17 | `Sources/AgentAccess/AgentAccessServer.swift`, `Sources/AgentAccess/AgentConnection.swift`, `Tests/AgentConnectionTests.swift` |
| T18 | `Sources/AgentAccess/AgentMarkerFiles.swift`, `Tests/AgentMarkerFilesTests.swift` |
| T19 | `Sources/AgentAccess/AgentCaptureService.swift` |
| T20 | `Sources/AgentAccess/AgentAnnotationBuilder.swift`, `Sources/AgentAccess/AgentHistoryOperations.swift`, `Tests/AgentAnnotationBuilderTests.swift` |
| T23 | `Helper/StdioMCPServer.swift`, `Tests/MCPServerTests.swift` |
| T24 | `Helper/ToolCatalog.swift`, `Tests/ToolCatalogTests.swift` |
| T26 | `scripts/build.sh`, `scripts/notarize.sh`, `scripts/sign-local.sh` |
| T27 | `project.yml`, `scripts/build-appstore.sh`, `scripts/package-appstore.sh` |

T19 und T20 arbeiten gegen die Schnittstellen aus Ebene 2 und kennen einander nicht; die
Prüfkette in T21, die beide aufruft, kommt deshalb erst danach.

**Ebene 4** — T28, T29, T30, T31, T33 gleichzeitig, danach T32:

| Aufgabe | Dateien |
|---|---|
| T28 | `Sources/Preferences/AgentAccessSection.swift`, `Sources/Preferences/GeneralTabView.swift` |
| T29 | `Sources/MikaScreenSnapApp.swift` |
| T30 | `Sources/AnnotationBottomBar.swift`, `Sources/FrameControlsView.swift` |
| T31 | `Sources/AnnotationCanvasView.swift` |
| T33 | `web/app/privacy/page.tsx` |

T32 verdrahtet Leiste und Leinwand im Editor und fasst `AnnotationEditor.swift` an — deshalb
nach T30 und T31, nicht daneben.

**Ebene 5** — T34, T35, T37, T38 gleichzeitig, danach T36:

| Aufgabe | Dateien |
|---|---|
| T34 | `Sources/AgentAccess/AgentCaptureService.swift`, `Sources/AgentAccess/AgentAnnotationBuilder.swift` |
| T35 | `Sources/AgentAccess/AgentHistoryOperations.swift` |
| T37 | `docs/prd.md`, `features/B01-bildschirmaufnahme/spec.md`, `CHANGELOG.md` |
| T38 | `AppStore/APP_STORE_CONNECT.md`, `AppStore/CHECKLISTE.md` |

T36 kann Meldungen in `Shared/AgentProtocol/` ändern, die T34 und T35 beim Nachziehen
berühren — deshalb zuletzt.

## Vor dem Bauen

- [ ] Die bisher uncommitteten Artefakte (Roadmap-Zeile im PRD, `features/index.md`,
      `features/17-agenten-schnittstelle/`) auf einem Feature-Branch sichern:
      `git checkout -b feature/17-agenten-schnittstelle`
- [ ] Developer-ID-Identität im Schlüsselbund (`security find-identity -v -p codesigning`) —
      wahrscheinlich nötig, um die Schnittstelle lokal auszuprobieren (T01 klärt es)
- [ ] Claude Code in der Fassung, gegen die T23 prüft (2.1.283 oder neuer), für AK-01 und AK-07
- [ ] Für T02 den Autor einplanen: Die Messung braucht einen von Hand gesperrten Bildschirm
- [ ] Keine Schlüssel oder Zugangsdaten nötig — das Feature kennt keine

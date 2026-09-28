# 17 · Agenten-Schnittstelle (MCP) — Systemdesign

Status: `architected` · Stand: 2026-09-28 · Stack-Profil: `swiftui-macos`

**Kein Code in diesem Dokument.** Es wird gelesen und freigegeben, nicht ausgeführt.

## Überblick

Ein Agent wie Claude Code startet ein kleines Hilfsprogramm, das im Programmpaket der App
liegt. Dieser **Helfer** spricht mit dem Agenten MCP über Standardein- und -ausgabe und
reicht jede Anfrage über eine lokale Socket-Datei an die **laufende App** weiter. Die App
nimmt auf, beschriftet, rahmt und sichert — nur sie hat die Bildschirmaufnahme-Berechtigung,
und nur sie entscheidet, ob eine Anfrage ausgeführt wird. Der Helfer hat keinerlei
Befugnis; er übersetzt, hält die Verbindung und startet die App, wenn sie nicht läuft.

Warum zwei Programme: macOS ordnet die Bildschirmaufnahme-Berechtigung dem Programm zu, das
einen Prozess verantwortet. Ein Prozess, den Claude Code im Terminal startet, gehört dem
Terminal — nicht Mika+ScreenSnap. Die Aufnahme muss deshalb in der App geschehen.

Der Präsentationsrahmen ist ein eigener Zeichenschritt **nach** den Anmerkungen. Editor und
Agent benutzen denselben.

## Oberflächen und Schnittstellen

Eine Menüleisten-App hat keine Routen. An ihre Stelle treten die Stellen, an denen jemand
mit dem Feature in Berührung kommt.

### Für den Nutzer

| Stelle | Zweck | Zugang |
|---|---|---|
| Einstellungen → *General* → *Privacy* | Schalter, Hinweis, Einrichtungsbefehl | Nutzer |
| Menüleistensymbol | Markierung, solange ein Agent verbunden ist | Nutzer |
| Menü, Gruppe *Programm* | „Agent connected — last capture …" | Nutzer |
| Editor, untere Leiste | Schaltfläche *Frame* mit Einstellfeld | Nutzer |

### Für den Agenten — die neun MCP-Werkzeuge

| Werkzeug | Zweck | Hinweis an den Agenten | AK |
|---|---|---|---|
| `list_displays` | Displays mit Nummer und Auflösung | nur lesend | 17 |
| `list_windows` | Fenster **einer** genannten App: Kennung, Titel, Größe | nur lesend | 15 |
| `capture_window` | Fenster einer App aufnehmen, vorderstes oder genanntes | nur lesend | 16 |
| `capture_screen` | ein Display aufnehmen | nur lesend | 18 |
| `capture_region` | Rechteck auf einem Display aufnehmen | nur lesend | 19 |
| `annotate_capture` | Anmerkungen und Rahmen auf eine Aufnahme legen | nur lesend | 24–29 |
| `save_capture` | Aufnahme mit letztem Ergebnis in den Verlauf sichern | schreibend, nicht zerstörend | 30–31 |
| `list_history` | Verlauf, 20 je Seite | nur lesend | 32 |
| `open_history_image` | Verlaufsbild als Aufnahme öffnen | nur lesend | 33 |

„Nur lesend" heißt: Das Werkzeug verändert keine Datei. Die Hinweise (`readOnlyHint`,
`destructiveHint: false`) sind laut MCP nur Hinweise; die Grenze zieht die App (siehe
*Zugriffsregeln*). Ein Werkzeug zum Löschen, Umbenennen oder Überschreiben gibt es nicht
(AK-35).

Jede Aufnahme-Antwort enthält **ein Bild** (PNG) und **einen Textblock** mit Kennung,
Originalgröße und Größe des gelieferten Bildes. Fehler kommen als Werkzeugergebnis mit
`isError`, nicht als Protokollfehler — sonst sähe das Modell sie nicht
*(modelcontextprotocol.io/specification/2026-07-28/server/tools, gelesen 2026-09-28)*.

## Komponentenstruktur

```
Mika+ScreenSnap.app
├── Contents/MacOS/MikaScreenSnap                  die App
│   ├── AgentAccess/                               NEU
│   │   ├── AgentAccessServer        lauscht am Socket, nur bei eingeschaltetem Schalter; zählt Verbindungen
│   │   ├── AgentConnection          eine je Helfer; liest Zeilen, beantwortet sie der Reihe nach
│   │   ├── AgentRequestHandler      die einzige Stelle mit Befugnis — Prüfreihenfolge siehe unten
│   │   ├── AgentCaptureService      Displays, Fenster, Aufnahme, Vorschau; ruft CaptureEngine ohne Oberfläche
│   │   ├── AgentCaptureStore        die zehn jüngsten Aufnahmen, nur im Speicher
│   │   ├── AgentAnnotationBuilder   Agentenangaben → vorhandene Anmerkungstypen, Koordinaten umrechnen
│   │   ├── AgentRequestValidator    Grenzen prüfen, Meldungen formulieren          (rein, getestet)
│   │   ├── AgentRateLimiter         30 in 60 Sekunden, für alle Agenten gemeinsam  (rein, getestet)
│   │   ├── ScreenLockCheck          Sperre, Bildschirmschoner, Ruhezustand, fremde Sitzung
│   │   └── AgentMarkerFiles         Schalter- und Startmarkierung im Gruppencontainer
│   ├── FrameRenderer                NEU — Rahmen um ein fertiges Bild             (rein, getestet)
│   ├── ImagePreview                 NEU — Verkleinerung auf 1600 px               (rein, getestet)
│   ├── CaptureEngine                GEÄNDERT — Aufnahmen ohne postCapture; „Nutzer wählt gerade aus"
│   ├── AnnotationEditor, -Canvas, -BottomBar   GEÄNDERT — Rahmen, siehe unten
│   ├── AppPreferences, SaveLocationStore, ScreenshotHistoryManager   GEÄNDERT
│   ├── GeneralTabView → AgentAccessSection     NEU
│   └── MikaScreenSnapApp            GEÄNDERT — Symbol, Menüeintrag, Start ohne Fenster
└── Contents/Helpers/ScreenSnapMCP.app          NEU — der Helfer, als eigenes kleines Paket
    └── Contents/MacOS/screensnap-mcp
        ├── StdioMCPServer           MCP-Zeilen auf stdin/stdout: Aushandlung, tools/list, tools/call, ping
        ├── ToolCatalog              die neun Werkzeuge mit Schema und Beschreibung
        └── AppLink                  Verbindung zur App; neu verbinden alle 5 s; App starten bei Bedarf

Geteilt von App und Helfer:  AgentProtocol   Nachrichtentypen zwischen Helfer und App (rein, getestet)
```

Wiederverwendet, nicht neu: `AnnotationRenderer.renderFinalImage` (zeichnet Anmerkungen ohne
Fenster), die Anmerkungstypen aus `AnnotationModels`, `selectableWindows` und
`excludedWindows` aus `CaptureEngine` (Ausschlussliste, eigene Fenster, Systemoberfläche,
Mindestgröße), `CaptureLog`, `StatusToast`, `ClipboardManager` (nur für die
*Copy*-Schaltflächen in den Einstellungen).

### Prüfreihenfolge im `AgentRequestHandler`

Jede Anfrage durchläuft dieselbe Kette. Die erste Stufe, die nein sagt, beantwortet sie.

```
1  Schalter an?                        nein → „Agent access is off …"                 AK-03, AK-09
2  Bildschirm gesperrt / Schoner?      ja   → „Screen is locked"                       AK-50   (nur Aufnahmen)
3  Aufnahmeberechtigung?               nein → „Screen Recording permission required"   AK-47   (nur Aufnahmen)
4  Eingaben gültig?                    nein → Feld und erlaubte Werte                  AK-29, AK-60
5  Nutzer wählt gerade aus?            ja   → warten, höchstens 30 s, sonst „Busy …"   AK-49   (nur Aufnahmen)
6  Grenze erreicht?                    ja   → „Too many captures — try again in n s"   AK-46   (Aufnahmen und Sichern)
7  ausführen
```

Die Grenze wird **nach** dem Warten geprüft, also beim Ausführen gezählt (EC-14).

### Ablauf einer Aufnahme

```
Agent ──tools/call──▶ Helfer ──JSON-Zeile──▶ App: Handler (Kette oben)
                                               └▶ AgentCaptureService
                                                    ├ SCShareableContent, selectableWindows / excludedWindows
                                                    ├ captureCGImage            (bestehend, ohne postCapture)
                                                    ├ Ton „Tink"                 (wenn captureSoundEnabled)
                                                    ├ AgentCaptureStore.add     (Speicher, keine Datei)
                                                    └ ImagePreview → PNG
Agent ◀──Bild + Text── Helfer ◀──JSON-Zeile── App
```

Kein Editor, kein `NSApp.activate()`, keine Zwischenablage, kein automatisches Sichern.

### Ablauf, wenn die App nicht läuft

```
Helfer: Schaltermarkierung vorhanden?   nein → „Agent access is off …"  (App wird nicht gestartet)
        Socket erreichbar?              ja   → weiterreichen
        App läuft?                      ja   → „Agent access is unavailable …"  (Socket fehlt trotz
                                               Schalter, etwa zu langer Pfad — siehe Einstellungen)
                                        nein → Startmarkierung schreiben,
                                               App öffnen (nicht aktivieren),
                                               alle 100 ms verbinden, höchstens 5 s
                                               danach → „Mika+ScreenSnap did not start …"  (OF-08)
App beim Start: Startmarkierung jünger als 30 s → keine Ersteinrichtung, kein Fenster; Markierung löschen
```

### Editor mit Rahmen

```
Annotations-Editor
├── Leinwand                  zeichnet bei *Frame* an: Hintergrund, Schatten, Bild mit runden Ecken,
│                             Anmerkungen auf die Bildfläche beschnitten; die Einpassung bezieht den
│                             Innenabstand ein; Werkzeuge arbeiten weiter im Bildkoordinatenraum
├── Untere Leiste
│   └── Schaltfläche *Frame*  an/aus; öffnet das Einstellfeld
│       └── Einstellfeld      Hintergrund (transparent · sechs Farbvorgaben · freie Farbe · sechs
│                             Verläufe) · Innenabstand 0–256 · Ecken 0–48 · Schatten an/aus
└── finalImage()              Anmerkungen → Rahmen → alle Ausgabewege
```

Zwei Stellen im Bestand ändern sich dabei, weil sie heute am Rahmen vorbeiliefen:

- `replaceAutoSavedIfNeeded` ersetzt die automatisch gesicherte Datei bisher nur, wenn
  Anmerkungen bestehen. Künftig auch, wenn der Rahmen an ist.
- *Pin* nimmt ohne Anmerkungen das Rohbild. Künftig das Rahmenbild, wenn der Rahmen an ist.

Die Rückfrage beim Verwerfen (`hasUnsavedChanges`) berücksichtigt einen eingeschalteten
Rahmen (AK-42). Das Ein- und Ausschalten des Rahmens ist **nicht** Teil von Rückgängig — die
Spec verlangt es nicht, und der Rahmen liegt außerhalb der Anmerkungsliste.

### Die vier Zustände je Oberfläche

| Oberfläche | leer | wartend | Fehler | gefüllt |
|---|---|---|---|---|
| Einstellungsabschnitt | Schalter aus, Hinweis sichtbar, kein Befehl | — | „Agent access unavailable: <Grund>", wenn der Socket nicht angelegt werden kann (Pfad zu lang, Sandbox verweigert) | Schalter an, Befehl und JSON mit *Copy* |
| Menüeintrag | fehlt, solange kein Agent verbunden ist | — | — | „Agent connected — no captures yet" bzw. „— last capture HH:mm:ss"; bei mehreren „Agents connected (n) — …" |
| Werkzeugaufruf | — | Start der App bis 5 s; Warten auf die Nutzerauswahl bis 30 s | Meldung als Werkzeugfehler (AK-46 bis AK-52) | Bild und Textblock |
| Rahmen-Einstellfeld | Rahmen aus | — | — | Rahmen an, Werte sichtbar |

## Datenmodell

Keine Datenbank. Was hinzukommt, sind zwei Einstellungsschlüssel, ein Wertetyp, zwei
flüchtige Zustände und drei Dateien in einem neuen Ordner.

### Neue Schlüssel in `UserDefaults` — **Änderung an `AppPreferences`**

| Schlüssel | Typ | Pflicht | Standard | Bedeutung |
|---|---|---|---|---|
| `agentAccessEnabled` | Bool | ja | `false` | Schalter aus AK-04 |
| `presentationFrameStyle` | Data (JSON eines `FrameStyle`) | nein | fehlt → Standardwerte | zuletzt benutzte Rahmenwerte (AK-39) |

Beide stehen in `AppPreferences.ownedDefaultsKeys`; der bestehende Test
`testResetListCoversEveryKeyTheAppWrites` erfasst sie damit. `resetAllPreferences()` setzt
den Schalter auf `false` und die Rahmenwerte auf den Standard (AK-40) — über die
Eigenschaften, damit deren `didSet` auch die Schaltermarkierung entfernt.

### `FrameStyle` — neu, Wertetyp

| Feld | Typ | Pflicht | Grenzen | Standard |
|---|---|---|---|---|
| `background` | Auswahl: `transparent` · `color` mit HEX · `gradient` mit Nummer | ja | Nummer 1–6 | `gradient` 1 |
| `padding` | Ganzzahl, Pixel des Bildes | ja | 0–256 | 64 |
| `cornerRadius` | Ganzzahl, Pixel des Bildes | ja | 0–48 | 12 |
| `shadow` | Bool | ja | — | an |

Fest und nicht einstellbar: Der Schatten ist Schwarz mit 35 % Deckkraft, 24 px
weichgezeichnet und 8 px nach unten versetzt. Er entsteht aus der **Umrissform** des Bildes,
nie aus dessen Pixeln (AK-45).

**Die sechs Verläufe (OF-01, Vorschlag).** Diagonal von oben links nach unten rechts. Wie die
Farbvorgaben des Editors sind sie Zeichenmaterial, keine Oberfläche — deshalb nur einer in
der Markenfarbe.

| Nr. | Name | Von | Nach |
|---|---|---|---|
| 1 | Teal | `#1D9E75` | `#9FE1CB` |
| 2 | Ozean | `#2563EB` | `#06B6D4` |
| 3 | Violett | `#7C3AED` | `#EC4899` |
| 4 | Abendrot | `#F97316` | `#FACC15` |
| 5 | Graphit | `#1A1A2E` | `#4B5563` |
| 6 | Nebel | `#E5E7EB` | `#F9FAFB` |

Graphit und Nebel sind die neutralen Hintergründe für helle bzw. dunkle Oberflächen.

### Editorzustand — **Änderung an `AnnotationStore`**, flüchtig

| Feld | Typ | Bedeutung |
|---|---|---|
| `frameEnabled` | Bool | bei jedem Öffnen `false` (AK-36) |
| `frameStyle` | `FrameStyle` | beim Öffnen aus `presentationFrameStyle`; jede Änderung schreibt dorthin zurück |

### `AgentCapture` — neu, nur im Speicher

| Feld | Typ | Pflicht | Bedeutung |
|---|---|---|---|
| `id` | Text, „c" + 8 Hexziffern | ja | Kennung für den Agenten (AK-23) |
| `original` | Bild | ja | die Aufnahme, nie verändert (AK-27) |
| `composed` | Bild | nein | letztes Ergebnis mit Anmerkungen und Rahmen, volle Auflösung (AK-31) |
| `previewSize` | Breite × Höhe | ja | Größe der verkleinerten Fassung |
| `createdAt` | Zeitpunkt | ja | nur für die Reihenfolge im Speicher |

`AgentCaptureStore` hält die zehn jüngsten; die elfte verdrängt die älteste. Beim Beenden
ist alles weg (AK-53). Es gibt keinen Weg, ihn auf die Platte zu schreiben, außer
`save_capture`.

### Nachrichten zwischen Helfer und App — neu, `AgentProtocol`

Eine JSON-Nachricht je Zeile, dieselbe Rahmung wie MCP über stdio.

| Nachricht | Felder |
|---|---|
| Anfrage | `id` (Zahl) · `operation` (eine der neun) · `arguments` (Objekt) |
| Antwort | `id` · entweder `result` (Objekt, Bild als Base64-PNG mit Breite und Höhe) oder `error` (`kind`, `message`) |

Eine Anfragezeile darf höchstens 1 MB lang sein; längere schließen die Verbindung. Antworten
haben keine Grenze, weil sie Bilder tragen.

### Dateien im Gruppencontainer — neu

Ort: `~/Library/Group Containers/CWJM4J4HFN.screensnap/`, ermittelt über die Systemfunktion
für Gruppencontainer, nie als fest verdrahteter Pfad.

| Datei | Was | Angelegt von | Entfernt von |
|---|---|---|---|
| `agent.sock` | Socket, Rechte nur für den Benutzer | App, wenn der Schalter an ist (auch beim Start) | App, wenn der Schalter ausgeht oder die App endet; eine veraltete beim nächsten Start |
| `agent-access.enabled` | leere Markierung „Schalter an" | App mit dem Schalter; beim Start abgeglichen | App, wenn der Schalter ausgeht oder zurückgesetzt wird |
| `agent-launch` | leere Markierung „vom Agenten gestartet" | Helfer, unmittelbar bevor er die App öffnet | App beim Start, immer; älter als 30 s gilt als veraltet |

Die Schaltermarkierung ist **keine Zugriffsregel.** Sie entscheidet nur, ob der Helfer die
App startet. Ob eine Anfrage ausgeführt wird, entscheidet allein die App anhand von
`agentAccessEnabled`. Wer die Markierung von Hand anlegt, erreicht damit nur, dass die App
startet und ablehnt.

### Gesicherte Dateien

Unverändert der Verlaufsordner, das Namensmuster und das Vorschaubild aus B09. Gesichert wird
über einen neuen Eintrag im `ScreenshotHistoryManager`, der wie `autoSave` einen
Verlaufseintrag einfügt — so erscheint das Bild auch in einem gerade offenen Verlauf-Browser —,
aber `autoSaveEnabled` nicht beachtet (AK-30).

### Löschregeln

| Daten | Wann weg | Wie |
|---|---|---|
| ungesicherte Agentenaufnahmen | nach zehn neueren oder beim Beenden | nur im Speicher |
| gesicherte Agentenaufnahmen | wie jede Aufnahme | Verlauf-Browser, *Clear History* (B09) |
| `agentAccessEnabled`, `presentationFrameStyle` | *Reset All Preferences* | `ownedDefaultsKeys` |
| die drei Dateien im Gruppencontainer | siehe Tabelle oben | App und Helfer |

Der Gruppencontainer-Ordner selbst bleibt bei einer Deinstallation liegen, wie bei jeder App
mit Gruppencontainer. Er enthält danach höchstens zwei leere Dateien und nie ein Bild.

## Zugriffsregeln

Die App hat keine Konten. Die Grenzen sind der Schalter, die Benutzergrenze des Systems, TCC
und die Ausschlussliste.

| Wer | Darf lesen | Darf schreiben | Erzwungen durch |
|---|---|---|---|
| Agent über den Helfer, Schalter an | Bildschirm ohne ausgeschlossene Apps, ohne eigene Fenster, ohne Zeiger · Fenstertitel **nur der genannten App** · Displays · Namen und Bilder aus dem Verlaufsordner | **neue** Dateien im Verlaufsordner, nur über `save_capture` | `AgentRequestHandler` bei jeder Anfrage; `excludedWindows`/`selectableWindows` vor jedem Aufnahmeaufruf; das Protokoll kennt kein Löschen, Umbenennen oder Überschreiben |
| Agent, Schalter aus | nichts | nichts | App lauscht nicht; lauscht sie doch, lehnt der Handler ab (Stufe 1) |
| Programm eines anderen Benutzers | nichts | nichts | Socket im Gruppencontainer **dieses** Benutzers, Rechte nur für ihn; zusätzlich vergleicht die App die Benutzerkennung der Gegenstelle mit ihrer eigenen |
| anderer Rechner | nichts | nichts | kein Netzwerk-Socket, nur ein lokaler Unix-Socket |
| beliebiges Programm desselben Benutzers, Schalter an | wie der Agent | wie der Agent | **nichts — bekannte, offengelegte Einschränkung** (AK-05, OF-02) |
| der Helfer selbst | nichts, was die App nicht erlaubt | nichts | hat keine Befugnis; jede Prüfung liegt in der App |

**Verlaufsbilder werden nur über ihren Namen geöffnet**, und nur Namen, die in der aktuellen
Verlaufsliste stehen, werden angenommen. Aus der Eingabe wird kein Pfad gebaut. Einträge, die
symbolische Links sind, erscheinen in der Agentenliste nicht und werden nicht geöffnet
(AK-59). Gelesen wird innerhalb der bestehenden Speicherklammer.

**Pfade in Antworten nennen das Benutzerverzeichnis als `~`.** Der Benutzername steht sonst
in jedem Pfad und ginge an den Anbieter des Agenten.

## Missbrauchsschutz

| Stelle | Limit | Verhalten bei Überschreitung | Wo konfiguriert |
|---|---|---|---|
| Aufnahmen und Sicherungen | 30 in 60 Sekunden, alle Agenten zusammen | „Too many captures — try again in n s"; nichts aufgenommen, nichts gesichert, kein Ton | `AgentRateLimiter`, Konstante im Code |
| Anmerkungen je Anfrage | 50 | Meldung mit Grenze, kein Ergebnis | `AgentRequestValidator` |
| Anmerkungstext | 500 Zeichen | Meldung mit Grenze, kein Ergebnis | `AgentRequestValidator` |
| Rahmenwerte, Strichstärke, Farbe, Koordinaten | Grenzen aus AK-26, AK-37 | Meldung mit Feld und erlaubten Werten | `AgentRequestValidator` |
| Anfragezeile | 1 MB | Verbindung wird geschlossen | `AgentConnection` |
| gleichzeitige Verbindungen | 8 | neunte wird sofort geschlossen | `AgentAccessServer` |
| Warten auf die Nutzerauswahl | 30 Sekunden | „Busy — the user is making a selection." | `AgentRequestHandler` |
| Kurzmeldung bei fehlender Berechtigung | eine je 60 Sekunden | weitere nur im Protokoll | `AgentRequestHandler` |

Geld kostet kein Aufruf. Die Grenzen schützen die Platte (Sicherungen), den Speicher
(Zeilenlänge, Verbindungen) und die Aufmerksamkeit des Nutzers (Kurzmeldungen).

## Externe Dienste

Die Anwendung ruft keinen Dienst auf und öffnet keinen Netzwerk-Socket. Der Empfänger ist
der Agent, den der Nutzer selbst verbunden hat, und von dort in der Regel dessen Anbieter.

| Empfänger | Wofür | Was geht hin | Was wird vorher entfernt |
|---|---|---|---|
| verbundener Agent (und dessen Anbieter) | Prüfen und Gestalten von Aufnahmen | Aufnahmen (Standard 1600 px, auf Anforderung voll) · Titel und Größen der Fenster der **genannten** App · Nummern und Auflösungen der Displays · Namen, Datum und Pixelgröße von Verlaufsbildern · Pfade gesicherter Dateien | Fenster ausgeschlossener Apps (entstehen gar nicht erst) · eigene Fenster und Overlays · Mauszeiger · Titel und Namen aller anderen Programme · jede Auskunft über die Ausschlussliste · Benutzername in Pfaden (`~`) · Inhalte der Zwischenablage |

**Was die Anwendung nicht verhindern kann**, steht in AK-05 und AK-61: Claude Code legt jedes
Bild aus einer Werkzeugantwort als Datei in seinem Sitzungsordner ab *(code.claude.com/docs/en/mcp,
ab v2.1.283, gelesen 2026-09-28)*. Dieses Verhalten gehört dem Agenten, nicht der App. Die
Spec ist dazu um eine Klarstellung ergänzt (OF-05).

**App-Prüfung.** Drei Richtlinien stützen die Gestaltung: 2.5.14 verlangt Einwilligung und ein
sichtbares oder hörbares Zeichen bei Bildschirmaufnahmen — das sind Schalter, Markierung und
Ton. 5.1.2(i) verlangt Offenlegung und Erlaubnis vor der Weitergabe an fremde KI — das sind
AK-05 und der Schalter. 2.4.5(iii) verbietet das Starten ohne Einwilligung — deshalb startet
der Helfer die App nur bei eingeschaltetem Schalter
*(developer.apple.com/app-store/review/guidelines, Stand 2026-06-08, gelesen 2026-09-28)*.

## Build und Signatur

| Teil | DMG-Fassung | Store-Fassung |
|---|---|---|
| Helfer-Paket | `Contents/Helpers/ScreenSnapMCP.app`, Bundle-Kennung `lu.daumedia.screensnap.mcp`, `LSUIElement` | dasselbe |
| Entitlements Helfer | App-Gruppe `CWJM4J4HFN.screensnap` · Hardened Runtime | App-Sandbox · App-Gruppe |
| Entitlements App | **zusätzlich** App-Gruppe | **zusätzlich** App-Gruppe (Zeile in der Entitlement-Tabelle von Feature 16) |
| Signatur | Helfer zuerst mit eigener Kennung, dann die App — ohne `--deep` | Xcode, eigenes Ziel im erzeugten Projekt, eingebettet nach `Contents/Helpers` |

Im Swift Package kommen zwei Ziele hinzu: die Bibliothek `AgentProtocol` unter `Shared/` und
das ausführbare Ziel des Helfers unter `Helper/`. Beide liegen **außerhalb** von `Sources/`,
weil das App-Ziel diesen Ordner vollständig einliest. `CLAUDE.md`, Abschnitt *File
Organization*, wird entsprechend ergänzt.

Ungeprüft und deshalb eine frühe Aufgabe: Ob die Sandbox für einen Unix-Socket im
Gruppencontainer zusätzlich `network.client`/`network.server` verlangt, ist nicht
dokumentiert. Die erste Aufgabe baut den Weg durch und liest die Sandbox-Meldungen mit. Nur
wenn dort ein Verbot steht, kommt das jeweilige Entitlement hinzu.

## Technische Entscheidungen

| # | Entscheidung | Alternative | Warum so |
|---|---|---|---|
| TE-01 | Zwei Programme: Helfer spricht MCP, die App nimmt auf | App selbst als stdio-Server | Ein vom Terminal gestarteter Prozess gehört dem Terminal; die Aufnahmeberechtigung der App gälte für ihn nicht. Außerdem liefe eine zweite App-Instanz |
| TE-02 | Unix-Socket im Gruppencontainer | XPC-Dienst · CFMessagePort · Socket auf localhost | XPC zwischen Apps braucht einen launchd-Dienst (SMAppService-Agent) — mehr Teile und ein weiterer Autostart nach 2.4.5(iii). CFMessagePort kennt keine Gegenstelle und antwortet nur synchron; Apple rät von rohen Mach-Ports ab. localhost verletzt AK-54. Der Socket im Gruppencontainer ist der dokumentierte Weg zwischen Sandbox- und Nicht-Sandbox-Programm *(developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.application-groups, gelesen 2026-09-28)* |
| TE-03 | Gruppenkennung `CWJM4J4HFN.screensnap` — mit Team-ID vorn, kurz | `group.lu.daumedia.screensnap` | Die Team-ID-Form braucht im DMG-Build kein Provisioning-Profil und löst ab macOS 15 keine Rückfrage aus. Kurz, weil ein Socket-Pfad höchstens 104 Byte lang sein darf: Mit diesem Namen reicht das für Benutzernamen bis 38 Zeichen; darüber greift der Fehlerzustand im Einstellungsabschnitt |
| TE-04 | Helfer als kleines App-Paket in `Contents/Helpers` | nacktes Kommandozeilenprogramm mit eingebetteter Info.plist | Beides funktioniert technisch. Das Paket gibt dem Helfer eine Bundle-Kennung — die Sandbox braucht sie für seinen Container, macOS 27 verweigert Prozessen ohne sie den Gruppencontainer —, und es ist der Weg, den Apple (DTS) für Werkzeuge in Store-Apps empfiehlt, die von außen gestartet werden |
| TE-05 | MCP selbst umgesetzt, Protokollfassung 2025-11-25 mit Aushandlung | offizielles Swift-SDK 0.12.1 | Das SDK ist als *Tier 3* eingestuft, vor 1.0 mit brechenden Nebenversionen, kennt die aktuelle Fassung 2026-07-28 auch nicht und brächte drei Abhängigkeiten in einen Sandbox-Helfer. Gebraucht werden fünf Methoden. Claude Code spricht stdio-Server ohnehin in der älteren Fassung an; fragt ein Client zuerst `server/discover`, antwortet der Helfer „Methode unbekannt", und der Client fällt auf die ältere zurück *(modelcontextprotocol.io, code.claude.com, gelesen 2026-09-28)* |
| TE-06 | Jede Prüfung in der App, keine im Helfer | Prüfungen im Helfer | Jeder kann den Helfer starten oder ersetzen. Eine Grenze gehört auf die Seite, die die Berechtigung hält |
| TE-07 | Helfer bleibt am Leben, verbindet sich alle 5 s neu, startet die App nur bei einem Werkzeugaufruf | App bei Sitzungsbeginn starten · Helfer beendet sich bei Verbindungsverlust | Claude Code verbindet stdio-Server nicht von selbst neu; ein beendeter Helfer wäre bis zum Neustart der Sitzung tot. Ein Start bei Sitzungsbeginn startete die App mit jeder Claude-Code-Sitzung |
| TE-08 | Zwei Markierungsdateien im Gruppencontainer (Schalter, Start) | Startargument · URL-Schema · Einstellungen der App lesen | Startargumente ignoriert macOS bei einem Aufruf aus der Sandbox. Ein URL-Schema öffnete die App für jede Website. Die Einstellungen der App kann der Sandbox-Helfer nicht lesen |
| TE-09 | Die Gegenstelle wird nur auf den Benutzer geprüft, nicht auf ihre Signatur | Signaturprüfung des Helfers über das Audit-Token der Verbindung | Sie bewiese nur, dass unser Helfer spricht — den kann jedes Programm starten. Wer den Helfer gestartet hat, ist mit öffentlichen Schnittstellen nicht verlässlich zu ermitteln (siehe OF-02) |
| TE-10 | Sperre über den Sitzungsschlüssel `CGSSessionScreenIsLocked` und den laufenden Bildschirmschoner-Prozess, dazu die dokumentierten Signale für Ruhezustand und fremde Sitzung | nur dokumentierte Signale · Endpoint Security | Für Sperre und Schoner gibt es **keine** dokumentierte Schnittstelle; Endpoint Security verlangt ein Entitlement, das Apple nur Sicherheitsprodukten gibt. Beides ist zur Anfragezeit abfragbar, also auch richtig, wenn die App erst während der Sperre startet. **Risiko:** kann mit einem macOS-Update brechen; die QA prüft AK-50 je macOS-Version von Hand |
| TE-11 | Rohe Unix-Sockets mit Dispatch-Quellen | Network.framework | Network.framework gibt den Deskriptor nicht heraus, den die Benutzerprüfung der Gegenstelle braucht |
| TE-12 | Rahmen als eigener Zeichenschritt nach den Anmerkungen | Rahmen als weitere Anmerkung | Ein Rahmen ändert die Bildgröße und liegt außerhalb der Bildfläche; Stapelreihenfolge und Rückgängig der Anmerkungen passen nicht darauf |
| TE-13 | Die JPEG-Kodierung legt Transparenz **immer** auf Weiß | nur beim Rahmen | Die Kodierung weiß nicht, woher Transparenz kommt. Nebenwirkung, gewollt: Fensteraufnahmen mit transparenten Ecken bekommen im JPEG weiße statt unbestimmter Ecken |
| TE-14 | Die Markierung am Menüleistensymbol wird zur Laufzeit gezeichnet | zweites Symbolbild | Kein neues Bild, das in `build.sh` und `project.yml` nachzutragen wäre |
| TE-15 | Fehler von Agentenanfragen gehen über eine **meldungsfreie** Variante von Speicherklammer und Sichern | Kurzmeldungen global unterdrücken | Die bestehenden Wege melden jeden Fehler als Kurzmeldung; AK-52 verlangt das nur bei fehlender Berechtigung. Eine Variante mit Ergebnis statt Meldung lässt die bestehenden Aufrufer unverändert |
| TE-16 | „Nutzer wählt gerade aus" als abgeleitete Eigenschaft der `CaptureEngine`, alle 100 ms abgefragt | Benachrichtigung aus jedem Overlay | Die Engine hält die fünf Controller ohnehin; eine Ableitung ändert keine der fünf Stellen. Die doppelten Controller-Verweise in `AppState` werden dabei geprüft und, wo tot, entfernt |
| TE-17 | Anmerkungskoordinaten: oben links als Ursprung, der Agent nennt die Bildgröße, auf die er sich bezieht | nur Pixel des Originals | Der Agent sieht die Vorschau, nicht das Original. Koordinaten aus der Vorschau, als Original gelesen, landen an falscher Stelle — und sind dabei gültig, fallen also nicht auf. Entschieden als OF-07 der Spec |
| TE-18 | Bilder an den Agenten als PNG, Metadaten als Textblock, kein `structuredContent` | JPEG · strukturierte Ausgabe | PNG bleibt bei Oberflächen scharf. Ältere Claude-Code-Fassungen verloren Bilder, wenn beides kam (behoben in v2.1.128) |

### Die offenen Fragen der Spec — Antworten aus dem Entwurf

Alle vier am 2026-09-28 vom Autor wie empfohlen entschieden; ebenso OF-05 bis OF-08, die der
Entwurf an die Spec zurückgab (AK-14, AK-24, AK-61, EC-02, EC-03 und EC-15 sind dort angepasst).

| Frage | Befund | Entscheidung |
|---|---|---|
| **OF-01** Farbverläufe | sechs Verläufe oben unter *FrameStyle* | übernommen |
| **OF-02** Wer fragt an? | Der aufrufende Prozess des Helfers ist mit öffentlichen Schnittstellen **nicht verlässlich** bestimmbar: Apple (DTS) nennt als einzige Stelle Endpoint Security mit eingeschränktem Entitlement; Prozess-IDs sind wiederverwendbar; `clientInfo` ist laut MCP selbst angegeben und „SHOULD NOT" für Sicherheitsentscheidungen dienen | beim Schalter bleiben. Eine Rückfrage je Agent könnte jedes Programm bestehen |
| **OF-03** Trägt die Store-Fassung die Schnittstelle? | **Technisch ja:** Socket im Gruppencontainer ist ausdrücklich für Sandbox-Programme dokumentiert, der Helfer bekommt eine eigene Sandbox. **Prüfung ungewiss:** Die Richtlinien sagen nichts über Hilfsprogramme, die andere Programme starten; eine Aussage von Apple (DTS) aus 2016 verlangte für Store-Werkzeuge noch eine geerbte Sandbox, das Rezept von 2024 geht ohne | 17 in beiden Ausgaben bauen, mit der Store-Fassung aber erst einreichen, **nachdem** die erste Einreichung aus Feature 16 angenommen ist — sonst hängen zwei Unbekannte an einer Prüfung |
| **OF-04** „Data Not Collected"? | Apple versteht unter *Erheben* das Übertragen vom Gerät durch App oder Entwickler. Die App überträgt nichts; sie übergibt an ein lokales Programm, das der Nutzer verbunden hat | beibehalten und die Übergabe in den Prüfungshinweisen des Store-Eintrags beschreiben |

## Abdeckung der Akzeptanzkriterien

Durchgegangen Zeile für Zeile aus `spec.md`.

| AK | Erfüllt durch | Anmerkung |
|---|---|---|
| AK-01 | Zusammenspiel: `capture_window` → `AgentCaptureService` ohne `postCapture`; keine Aktivierung, kein automatisches Sichern | Gesamtabnahme, manuell mit Claude Code |
| AK-02 | `excludedWindows` in allen drei Aufnahmewegen; `selectableWindows` für die Fensteranfrage; eine gemeinsame Meldung für „läuft nicht / kein Fenster / ausgeschlossen" | Gesamtabnahme |
| AK-03 | Helfer: fehlende Schaltermarkierung · App: Stufe 1 der Prüfkette | Standard `false` in `AppPreferences` |
| AK-04 | `AgentAccessSection` im Abschnitt *Privacy* von `GeneralTabView`, unter `ExcludedAppsSection` | |
| AK-05 | `AgentAccessSection`, Hinweistext immer sichtbar | Wortlaut aus der Spec |
| AK-06 | `AgentAccessSection`: `claude mcp add --scope user mika-screensnap -- "<Pfad zum Helfer>"` und JSON-Eintrag, Pfad aus dem laufenden Paket; *Copy* über `ClipboardManager` | Befehlsform geprüft mit Claude Code 2.1.283 |
| AK-07 | Befehl aus AK-06 mit Geltung für alle Projekte (`--scope user`) | manuell |
| AK-08 | Helfer `AppLink`: Startmarkierung, App öffnen ohne Aktivierung, verbinden bis 5 s · App: Startmarkierung unterdrückt Ersteinrichtung und jedes Fenster | Nur bei Schaltermarkierung (2.4.5(iii)) |
| AK-09 | `didSet` von `agentAccessEnabled`: Server schließt Socket und Verbindungen, Schaltermarkierung weg · Helfer antwortet danach AK-03 | zusätzlich Stufe 1 bei jeder Anfrage |
| AK-10 | `MikaScreenSnapApp`: Symbol mit gezeichneter Markierung, wenn Schalter an und `AgentAccessServer` mindestens eine Verbindung zählt | Verbindungsende wird sofort erkannt; Grenze 5 s |
| AK-11 | Menüeintrag in der Gruppe *Programm*, gespeist aus Verbindungszahl und Zeit der letzten Agentenaufnahme | EC-01: Zahl bei mehreren |
| AK-12 | `AgentCaptureService`: „Tink" nach `captureSoundEnabled` | |
| AK-13 | `AgentCaptureService` ruft `captureCGImage`, nie `postCapture`; `activates = false` beim Start | Ausnahme zu B01/AK-18 |
| AK-14 | `AgentCaptureStore` nur im Speicher; PNG entsteht im Speicher und geht über den Socket; Helfer schreibt nichts | Claude Codes eigene Ablage liegt außerhalb (OF-05) |
| AK-15 | `list_windows`: `selectableWindows`, gefiltert auf die genannte App | nie eine Liste aller Programme |
| AK-16 | `capture_window`: Abgleich über angezeigten Namen ohne Groß-/Kleinschreibung oder Bundle-Kennung; bestehender Einzelfensterweg (Filter „fensterunabhängig", Maßstab aus dem Filter) | |
| AK-17 | `list_displays`: Displays von links nach rechts, dann oben nach unten nummeriert; Auflösung aus Punktgröße × Maßstab des Filters | kein `NSScreen.main` (CLAUDE.md) |
| AK-18 | `capture_screen`: ohne Nummer `NSScreen.underPointer` wie heute | |
| AK-19 | `capture_region`: Rechteck in Display-Punkten ist bereits der Quellausschnitt; Schnitt mit den Display-Grenzen | EC-05 |
| AK-20 | `ImagePreview`: längere Kante ≤ 1600, nie vergrößert; Parameter für volle Auflösung | Test |
| AK-21 | kurzer Weg: ein Aufnahmeaufruf, PNG im Speicher, eine Zeile über den Socket | Messung in der QA |
| AK-22 | `captureCGImage` mit ausgeschaltetem Zeiger; Zeiger-Overlay über `excludedWindows` | bestehend |
| AK-23 | `AgentCaptureStore`, zehn Plätze | |
| AK-24 | `annotate_capture` → `AgentAnnotationBuilder` (Umrechnung aus der genannten Bildgröße und von oben links auf den Bildraum der Anmerkungen) → vorhandene Anmerkungstypen → `AnnotationRenderer.renderFinalImage` | TE-17; Umrechnung getestet |
| AK-25 | derselbe Renderer, dieselben Anmerkungstypen wie der Editor | |
| AK-26 | `AgentAnnotationBuilder`: fehlende Farbe/Stärke aus `defaultStrokeNSColor`/`defaultStrokeWidth`; Validator: HEX, {2, 4, 6} | |
| AK-27 | `annotate_capture` zeichnet immer auf `original`, ersetzt `composed` | |
| AK-28 | `FrameRenderer` mit Grenzen aus `FrameStyle`; fehlende Werte = Standard, **nicht** `presentationFrameStyle` | |
| AK-29 | `AgentRequestValidator`, Stufe 4: Feld und erlaubte Werte, kein Ergebnis, kein stilles Korrigieren | Test |
| AK-30 | `save_capture` → neuer Eintrag im `ScreenshotHistoryManager` (Namensmuster, Format, Vorschaubild, Listeneintrag), unabhängig von `autoSaveEnabled`; Pfad mit `~` | |
| AK-31 | `save_capture` kodiert `composed` (sonst `original`) in voller Auflösung | |
| AK-32 | `list_history`: Verlaufsliste neu einlesen, neueste zuerst, 20 je Seite | ohne symbolische Links (AK-59) |
| AK-33 | `open_history_image` legt eine `AgentCapture` an; danach dieselben Werkzeuge | |
| AK-34 | Sichern schreibt immer eine neue Datei; es gibt keinen Überschreibweg im Protokoll | |
| AK-35 | `ToolCatalog`: neun Werkzeuge, keines löscht, benennt um oder überschreibt | Test gegen den Katalog |
| AK-36 | `AnnotationStore.frameEnabled = false` bei jedem Öffnen | |
| AK-37 | Einstellfeld; Leinwand zeichnet Rahmen sofort; Grenzen aus `FrameStyle` | |
| AK-38 | Standardwerte von `FrameStyle` | Test |
| AK-39 | `presentationFrameStyle` wird bei jeder Änderung geschrieben und beim Öffnen gelesen | |
| AK-40 | `resetAllPreferences()` setzt beide neuen Schlüssel | bestehender Test über `ownedDefaultsKeys` |
| AK-41 | `finalImage()`: Anmerkungen → Rahmen → Kopieren, Sichern, Sichern unter, Anheften; Größe = Bild + 2 × Abstand | *Pin* und `replaceAutoSavedIfNeeded` angepasst |
| AK-42 | `hasUnsavedChanges` berücksichtigt `frameEnabled` | |
| AK-43 | Renderer zeichnet Anmerkungen in Bildgröße, Rahmen danach; Leinwand beschneidet auf die Bildfläche | |
| AK-44 | TE-13: JPEG-Kodierung legt Transparenz auf Weiß; PNG bleibt transparent | Test |
| AK-45 | `FrameRenderer`: Schatten aus der Umrissform, einfarbig; B04-Zensur liegt vorher im Bild | Test |
| AK-46 | `AgentRateLimiter`, Stufe 6, gemeinsam für alle Verbindungen | Test |
| AK-47 | Stufe 3; Kurzmeldung über `CaptureLog.report`, höchstens eine je Minute; Menühinweis wie bisher | |
| AK-48 | eine Meldung für drei Fälle: App nicht gefunden, keine auswählbaren Fenster, alle ausgeschlossen | ausgeschlossene Fenster fehlen in `selectableWindows` schon heute |
| AK-49 | Stufe 5: abgeleitete Eigenschaft „Nutzer wählt gerade aus" der `CaptureEngine`, 30 s | eigene Overlays sind ohnehin nicht im Bild (`excludedWindows`) |
| AK-50 | `ScreenLockCheck`, Stufe 2 | TE-10: undokumentiert, manuelle QA je macOS-Version |
| AK-51 | `AgentCaptureStore` bzw. Namensabgleich mit der Verlaufsliste | |
| AK-52 | Fehler als Werkzeugfehler; Protokoll unter neuer Kategorie `agent`; meldungsfreie Wege (TE-15) | Kurzmeldung nur Stufe 3 |
| AK-53 | `AgentCaptureStore` nur im Speicher | |
| AK-54 | nur ein Unix-Socket; `lsof -i` zeigt ihn nicht | Unix-Sockets erscheinen unter `lsof -U` |
| AK-55 | Socket im Gruppencontainer des Benutzers mit Rechten nur für ihn; Benutzerabgleich der Gegenstelle | |
| AK-56 | Kategorie `agent` protokolliert nur Art der Anfrage und Art des Fehlers | Test über die Meldungsbildung |
| AK-57 | Weichzeichnen/Verpixeln aus B04, im Renderer flach eingerechnet; gesichert wird `composed` | |
| AK-58 | Kein Agentenweg ruft die Zwischenablage | |
| AK-59 | Öffnen nur über Namen aus der aktuellen Liste, symbolische Links ausgeschlossen | Test |
| AK-60 | `AgentRequestValidator`: 500 Zeichen, 50 Anmerkungen | Test |
| AK-61 | Änderung an `web/app/privacy/page.tsx` | Aufgabe in `tasks.md` |

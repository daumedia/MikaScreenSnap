# 17 · Agenten-Schnittstelle (MCP) — Spezifikation

Status: `planned` · Stand: 2026-09-28

> **Dieses Feature verschiebt zwei Grenzen des PRD.**
>
> 1. *Nicht im Scope · Bildbearbeitung über Annotation hinaus* (OF-01, bestätigt
>    2026-08-25): Der Präsentationsrahmen — Hintergrund, Innenabstand, Ecken, Schatten —
>    geht darüber hinaus. Er ist die **einzige** Ausnahme. Filter, Ebenen, Zuschneiden,
>    Farbkorrektur, Geräte-Mockups, Collagen und Effekte bleiben ausgeschlossen.
> 2. *Datenschutz · Kein Bildinhalt verlässt das Gerät*: Die Anwendung baut weiterhin keine
>    Verbindung auf. Sie übergibt Aufnahmen aber auf Anforderung an einen lokal verbundenen
>    Agenten, dessen Modell in der Regel beim Anbieter läuft. Wie bei der Zwischenablage ist
>    das keine Übertragung der Anwendung, aber eine Folge ihres Verhaltens.
>
> Nachzuführen sind `docs/prd.md` — *Im Scope*, *Nicht im Scope*, *Datenschutz* und OF-11
> (mit dieser Spec entschieden) — sowie B01/AK-18, dessen „ausnahmslos" für
> Agentenaufnahmen nicht mehr gilt (hier AK-13). Bis das geschehen ist, widersprechen sich
> die Artefakte.

## Zweck

Ein KI-Agent wie Claude Code kann über Mika+ScreenSnap den Bildschirm aufnehmen, das
Ergebnis beschriften, rahmen und im Verlauf ablegen. Er soll damit vor allem die Oberfläche
einer App, die er gerade baut, selbst ansehen und prüfen. Dazu bekommt der Editor einen
Präsentationsrahmen, den der Nutzer auch von Hand setzen kann.

Vorbild ist [Moonjar](https://moonjar.ai/). Übernommen wird der Kern — Aufnahme auf Zuruf
eines Agenten —, nicht das Mockup-Studio drumherum.

## Abhängigkeiten

| Braucht | Status | Warum |
|---|---|---|
| B01 Bildschirmaufnahme | approved | liefert die Aufnahmeformen, die der Agent anfordert |
| B02 App-Ausschluss | approved | die Liste gilt für Agentenaufnahmen genauso — sie ist die einzige Zugriffsregel der Anwendung |
| B03 Anmerkungs-Editor | approved | Werkzeuge und Darstellung der Anmerkungen; bekommt den Rahmen |
| B04 Bereiche zensieren | approved | Weichzeichnen und Verpixeln, auch für den Agenten |
| B09 Screenshot-Verlauf | approved | Ziel jeder gesicherten Agentenaufnahme und Quelle für Verlaufsbilder |
| B11 Einstellungen | approved | beherbergt den Schalter; *Reset All Preferences* muss ihn und die Rahmenwerte erfassen |
| B15 Menüleisten-Hub | approved | das Symbol zeigt an, dass ein Agent verbunden ist |
| 16 App-Store-Auslieferung | review | die Schnittstelle gibt es in beiden Ausgaben; die Store-Fassung muss sie unter Sandbox tragen (OF-03) |

## User Stories

- **US-01** · Als Entwickler möchte ich, dass mein Agent das Fenster der App aufnimmt, die
  er gerade baut, damit er sein Ergebnis selbst prüft, ohne dass ich Screenshots in den
  Chat ziehe.
- **US-02** · Als Entwickler möchte ich meinem Agenten sagen können „Bild vom Fenster X,
  Pfeil auf Y, mit Rahmen", damit ein fertiges Bild im Verlauf liegt, ohne dass ich den
  Editor öffne.
- **US-03** · Als Nutzer möchte ich selbst entscheiden, ob ein Agent überhaupt aufnehmen
  darf, und jederzeit merken, wann er es tut.
- **US-04** · Als Nutzer möchte ich, dass meine Ausschlussliste auch für Agenten gilt,
  damit ich nicht zwei Listen pflegen muss.
- **US-05** · Als Nutzer möchte ich einem Screenshot im Editor einen Rahmen mit
  Hintergrund, Abstand, Ecken und Schatten geben, damit er ohne zweites Programm
  vorzeigbar ist.
- **US-06** · Als Entwickler möchte ich einen Agenten mit einem kopierten Befehl
  verbinden, ohne Dokumentation zu lesen.

## Nicht im Scope

- **Geräte-Mockups, Collagen, Effekte** (Motion Blur, Grain, Dither, Vergrößerungslupe) —
  bleiben Nicht-Ziel nach OF-01 im PRD. Der Rahmen ist die einzige Ausnahme.
- **Bildschirmvideo und GIF** — OF-01, unverändert.
- **Was Moonjar um die Aufnahme baut:** Versionsgeschichte je Bild, gelernte
  Stilvorlieben, eine Bibliothek nach Produkt. Die Bibliothek ist hier der Verlauf (B09).
- **Andere Programme bedienen** — klicken, tippen, einen Simulator starten. Der Agent nimmt
  nur auf; Bedienen ist Sache anderer Werkzeuge.
- **Löschen, Umbenennen oder Überschreiben durch den Agenten** — Aufräumen bleibt beim
  Verlauf-Browser und *Clear History* (B09).
- **Freihand, Lineal und Auswahl als Agentenwerkzeuge** — Freihand braucht eine Mausspur,
  Lineal und Auswahl erzeugen keine Anmerkung.
- **Texterkennung (B05), Farbpipette (B06) und Anheften (B08) über den Agenten** — ein
  eigenes Feature, falls gewünscht.
- **Zwischenablage durch den Agenten** — sie gehört dem Nutzer (AK-58).
- **Zugriff von einem anderen Rechner** — die Schnittstelle ist nur lokal erreichbar
  (AK-54).
- **Am Rahmen:** Fensterrahmen- oder Titelleisten-Attrappen, Text im Rahmen, Wasserzeichen.

## Akzeptanzkriterien

Jedes Kriterium ist ohne Codekenntnis prüfbar. Meldungen an den Agenten stehen im
englischen Wortlaut, weil die Oberfläche englisch ist.

**Verbunden** heißt im Folgenden: Ein Agent hat die Schnittstelle eingebunden und läuft —
etwa eine offene Claude-Code-Sitzung, in der sie eingerichtet ist.

### Abnahme

Die beiden Kriterien, an denen der Autor das Feature selbst abnimmt. Sie fassen
Einzelkriterien weiter unten zusammen und werden trotzdem als Ganzes vorgeführt.

- **AK-01** · Angenommen, die Schnittstelle ist eingeschaltet, Claude Code ist verbunden
  und eine gerade gebaute App zeigt ein Fenster, wenn in Claude Code „nimm das Fenster von
  <App> auf und beschreib, was du siehst" eingegeben wird, dann beschreibt Claude den
  Fensterinhalt zutreffend — und dabei öffnet sich kein Editor, im Verlaufsordner entsteht
  keine Datei, und das Programm, das vorher im Vordergrund war, bleibt es.
- **AK-02** · Angenommen, eine App steht auf der Ausschlussliste und hat ein sichtbares
  Fenster, wenn der Agent nacheinander ihr Fenster, ein Vollbild und einen Bereich über
  diesem Fenster anfordert, dann ist ihr Fenster in keinem Ergebnis zu sehen, und die
  Fensteranfrage wird wortgleich beantwortet wie bei einer App, die nicht läuft (AK-48).

### Freigabe und Einrichtung

- **AK-03** · Angenommen, die Anwendung ist neu installiert oder *Reset All Preferences*
  wurde ausgeführt, wenn ein Agent eine Aufnahme anfordert, dann wird nichts aufgenommen
  und der Agent erhält „Agent access is off. Turn it on in Mika+ScreenSnap → Settings →
  General."
- **AK-04** · Angenommen, die Einstellungen sind offen, wenn der Reiter *General* gewählt
  wird, dann steht im Abschnitt *Privacy*, bei der Ausschlussliste, ein Schalter *Allow
  agent access* — ausgeschaltet, solange der Nutzer ihn nicht umgelegt hat.
- **AK-05** · Angenommen, der Abschnitt ist sichtbar, wenn der Schalter betrachtet wird,
  dann steht darunter, **unabhängig von seiner Stellung**: „Agents can capture your screen
  through Mika+ScreenSnap. Captures go to the agent and usually on to its provider.
  Excluded apps stay excluded. While this is on, any program running under your account
  can request captures."
- **AK-06** · Angenommen, der Schalter ist eingeschaltet, wenn der Abschnitt angezeigt
  wird, dann stehen darunter der Befehl, mit dem Claude Code die Schnittstelle einbindet,
  und der Konfigurationseintrag für andere Agenten, jeweils mit einer Schaltfläche *Copy*;
  ein Klick legt genau diesen Text in die Zwischenablage.
- **AK-07** · Angenommen, der kopierte Befehl wurde in einem Terminal ausgeführt, wenn
  danach eine neue Claude-Code-Sitzung eine Aufnahme anfordert, dann entsteht sie — ohne
  dass eine Datei von Hand bearbeitet oder ein weiterer Befehl ausgeführt wurde.
- **AK-08** · Angenommen, der Schalter ist eingeschaltet und die Anwendung läuft nicht,
  wenn ein Agent eine Anfrage stellt, dann startet sie ohne sichtbares Fenster — auch ohne
  Ersteinrichtung —, und die Anfrage ist in unter 5 Sekunden beantwortet.
- **AK-09** · Angenommen, ein Agent ist verbunden, wenn der Schalter ausgeschaltet wird,
  dann wird seine nächste Anfrage wie in AK-03 abgewiesen — ohne Neustart von Anwendung
  oder Agent.

### Sichtbarkeit

- **AK-10** · Angenommen, ein Agent ist verbunden, wenn die Menüleiste betrachtet wird,
  dann trägt das Symbol der Anwendung eine Markierung, die es ohne Agent nicht trägt, in
  heller und dunkler Menüleiste erkennbar (B15/AK-02). Endet die Verbindung, verschwindet
  die Markierung innerhalb von 5 Sekunden.
- **AK-11** · Angenommen, ein Agent ist verbunden, wenn das Menü geöffnet wird, dann steht
  dort „Agent connected — last capture <HH:mm:ss>" oder, vor der ersten Aufnahme, „Agent
  connected — no captures yet".
- **AK-12** · Angenommen, der Auslöseton ist eingeschaltet (Standard), wenn ein Agent
  aufnimmt, dann erklingt „Tink" wie bei B01/AK-19; ist er ausgeschaltet, bleibt es still.

### Aufnehmen

- **AK-13** · Angenommen, ein Agent nimmt auf, wenn die Aufnahme entsteht, dann öffnet
  sich **kein** Editor, und das Programm im Vordergrund bleibt im Vordergrund.
  *(Ausnahme zu B01/AK-18.)*
- **AK-14** · Angenommen, das automatische Sichern ist eingeschaltet, wenn ein Agent
  aufnimmt, ohne das Sichern anzufordern, dann legt weder die Anwendung noch ihr Helfer eine
  Datei an — weder im Verlaufsordner noch in einem temporären Ordner —, und der Verlauf
  bleibt unverändert. *(Was der Agent mit dem erhaltenen Bild tut, liegt außerhalb der
  Anwendung: Claude Code legt es in seinem Sitzungsordner ab — OF-05.)*
- **AK-15** · Angenommen, eine App hat mehrere sichtbare Fenster, wenn der Agent die
  Fenster dieser App anfragt, dann erhält er je Fenster Titel und Größe in Pixeln — und
  nichts über andere Programme.
- **AK-16** · Angenommen, der Agent nennt eine App mit ihrem angezeigten Namen, in
  beliebiger Groß- und Kleinschreibung, oder mit ihrer Bundle-Kennung, wenn er ihr Fenster
  anfordert, dann erhält er das vorderste Fenster dieser App — oder, wenn er eines aus der
  Liste aus AK-15 nennt, genau dieses. Das Bild zeigt nur das Fenster, ohne Hintergrund
  (wie B01/AK-11).
- **AK-17** · Angenommen, zwei Displays sind angeschlossen, wenn der Agent die Displays
  anfragt, dann erhält er je Display eine Nummer und die Auflösung in Pixeln.
- **AK-18** · Angenommen, der Agent fordert ein Vollbild an, ohne ein Display zu nennen,
  wenn die Aufnahme entsteht, dann zeigt sie das Display unter dem Mauszeiger (wie
  B01/AK-02); nennt er eine Nummer aus AK-17, dann dieses Display.
- **AK-19** · Angenommen, der Agent nennt ein Display und ein Rechteck in Punkten, gemessen
  von dessen linker oberer Ecke, wenn die Aufnahme entsteht, dann zeigt sie genau diesen
  Ausschnitt in der Pixelauflösung dieses Displays. Ragt das Rechteck über den Rand, wird
  es auf das Display beschnitten.
- **AK-20** · Angenommen, eine Aufnahme ist entstanden, wenn der Agent sie erhält, dann
  ist ihre längere Kante höchstens 1600 Pixel, und die Antwort nennt die Originalgröße;
  kleinere Aufnahmen werden nicht vergrößert. Fordert der Agent ausdrücklich volle
  Auflösung an, erhält er das Bild pixelgleich zur Aufnahme.
- **AK-21** · Angenommen, keine andere Anfrage und keine Auswahl des Nutzers ist offen,
  wenn der Agent ein Fenster anfordert, dann liegt die Antwort in unter 2 Sekunden vor.
- **AK-22** · Angenommen, der Mauszeiger steht über dem aufgenommenen Bereich, wenn ein
  Agent aufnimmt, dann ist er nicht im Bild (wie B01/AK-21).
- **AK-23** · Angenommen, der Agent hat eine Aufnahme erhalten, wenn er sie später
  beschriften, rahmen oder sichern will, dann verweist er auf sie über eine Kennung aus der
  Antwort. Die zehn jüngsten Aufnahmen bleiben so erreichbar, bis die Anwendung beendet
  wird.

### Anmerkungen und Rahmen über den Agenten

- **AK-24** · Angenommen, der Agent hat eine Aufnahme, wenn er Anmerkungen dazu schickt,
  dann erhält er das Bild mit diesen Anmerkungen zurück. Verfügbar sind Pfeil, Rechteck,
  Ellipse, Linie, Text, Hervorheben, Weichzeichnen und Verpixeln, jeweils mit Position,
  Farbe und Strichstärke. Positionen sind Pixel mit Ursprung oben links; der Agent nennt mit
  jeder Anfrage die Bildgröße, auf die sie sich beziehen — die der gelieferten Vorschau oder
  die des Originals —, und die Anmerkung landet in beiden Fällen an derselben Stelle des
  Bildes. Jede andere Bildgröße wird nach AK-29 abgewiesen (OF-07).
- **AK-25** · Angenommen, der Agent setzt eine Anmerkung, wenn sie neben eine im Editor
  gezeichnete Anmerkung gleicher Art, Farbe und Stärke gelegt wird, dann sehen beide gleich
  aus.
- **AK-26** · Angenommen, der Agent nennt keine Farbe oder keine Strichstärke, wenn die
  Anmerkung entsteht, dann gelten die Standardwerte aus den Einstellungen (B11, Reiter
  *Annotation*). Die Farbe ist frei als HEX-Wert wählbar, die Strichstärke eine der drei
  Stufen 2, 4 oder 6 (B03/AK-14).
- **AK-27** · Angenommen, der Agent hat Anmerkungen gesetzt, wenn er für dieselbe Aufnahme
  neue schickt, dann zeigt das Ergebnis nur die neuen. Die Aufnahme selbst wird nie
  verändert; der Agent kann jederzeit neu ansetzen.
- **AK-28** · Angenommen, der Agent fordert einen Rahmen an, wenn er das Ergebnis erhält,
  dann trägt es Hintergrund, Innenabstand, Ecken und Schatten wie im Editor, innerhalb
  derselben Grenzen (AK-37). Werte, die er nicht nennt, stehen auf den Standardwerten aus
  AK-38 — nicht auf den zuletzt im Editor benutzten.
- **AK-29** · Angenommen, der Agent nennt einen unzulässigen Wert — Strichstärke 5,
  Innenabstand 300, eine Koordinate außerhalb des Bildes, eine Farbe, die kein HEX-Wert
  ist —, wenn er die Anfrage schickt, dann erhält er eine Meldung, die das Feld und die
  erlaubten Werte nennt, und es entsteht kein Ergebnis. Nichts wird stillschweigend auf den
  nächsten zulässigen Wert gesetzt.

### Sichern und Verlauf

- **AK-30** · Angenommen, der Agent fordert das Sichern einer Aufnahme an, wenn die Datei
  entsteht, dann liegt sie im Verlaufsordner, im eingestellten Format, mit dem Namensmuster
  aus B09/AK-03 und einem Vorschaubild (B09/AK-06), und sie erscheint im Verlauf-Browser.
  Die Antwort nennt den Dateipfad. Das gilt auch bei ausgeschaltetem automatischen Sichern
  — der Auftrag des Agenten ist ausdrücklich, wie `⌘S`.
- **AK-31** · Angenommen, die Aufnahme trägt Anmerkungen oder einen Rahmen, wenn sie
  gesichert wird, dann enthält die Datei genau das, was der Agent zuletzt zurückerhalten
  hat — in voller Auflösung.
- **AK-32** · Angenommen, Aufnahmen liegen im Verlauf, wenn der Agent den Verlauf anfragt,
  dann erhält er die 20 jüngsten mit Dateiname, Datum und Pixelgröße, neueste zuerst, und
  auf Nachfrage die jeweils nächsten 20.
- **AK-33** · Angenommen, der Agent öffnet ein Bild aus dem Verlauf, wenn er es erhält,
  dann gilt dafür dasselbe wie für eine frische Aufnahme: Größe nach AK-20, Anmerkungen,
  Rahmen, Sichern.
- **AK-34** · Angenommen, der Agent hat ein Verlaufsbild bearbeitet und sichert es, wenn
  danach der Verlaufsordner geöffnet wird, dann liegt das Ergebnis als **neue** Datei neben
  dem Original, und das Original ist byte-gleich zu vorher.
- **AK-35** · Angenommen, ein Agent ist verbunden, wenn er die angebotenen Funktionen
  abfragt, dann ist keine darunter, die eine Datei löscht, umbenennt oder überschreibt.

### Präsentationsrahmen im Editor

- **AK-36** · Angenommen, der Editor öffnet ein Bild, wenn er erscheint, dann ist der
  Rahmen aus — bei jeder Aufnahme und jedem Bild aus dem Verlauf.
- **AK-37** · Angenommen, der Editor ist offen, wenn *Frame* eingeschaltet wird, dann zeigt
  die Ansicht das Bild mit Rahmen, und einstellbar sind:
  Hintergrund — transparent, eine der sechs Farbvorgaben des Editors (B03/AK-13), eine
  freie Farbe oder einer von sechs Farbverläufen;
  Innenabstand von 0 bis 256 Pixel des Bildes;
  Eckenradius des Bildes von 0 bis 48 Pixel;
  Schatten an oder aus.
  Jede Änderung ist sofort in der Ansicht sichtbar.
- **AK-38** · Angenommen, *Frame* wird zum ersten Mal eingeschaltet, wenn der Rahmen
  erscheint, dann gelten die Standardwerte: erster Farbverlauf, Innenabstand 64, Ecken 12,
  Schatten an.
- **AK-39** · Angenommen, der Nutzer hat Rahmenwerte geändert, wenn er bei einem späteren
  Bild *Frame* einschaltet, dann stehen die zuletzt benutzten Werte da — auch nach einem
  Neustart der Anwendung.
- **AK-40** · Angenommen, *Reset All Preferences* wird ausgeführt, wenn danach *Frame*
  eingeschaltet wird, dann gelten wieder die Werte aus AK-38 — und der Schalter aus AK-04
  steht auf aus.
- **AK-41** · Angenommen, der Rahmen ist an, wenn das Bild kopiert, gesichert, unter neuem
  Namen gesichert oder angeheftet wird, dann trägt das Ergebnis den Rahmen. Seine
  Pixelgröße ist die des Bildes plus zweimal den Innenabstand in Breite und Höhe.
- **AK-42** · Angenommen, der Rahmen ist an und es bestehen keine Anmerkungen, wenn
  `Escape` gedrückt wird, dann zählt der Rahmen als Änderung: Es erscheint „Discard
  Changes?" wie bei B03/AK-30.
- **AK-43** · Angenommen, eine Anmerkung reicht bis an den Bildrand, wenn der Rahmen an ist,
  dann endet sie an der Kante des Bildes und ragt nicht in den Rahmen.
- **AK-44** · Angenommen, das Format steht auf JPEG und der Hintergrund auf transparent,
  wenn gesichert wird, dann ist der Hintergrund in der Datei weiß — JPEG kennt keine
  Transparenz. Im PNG bleiben Hintergrund und abgerundete Ecken transparent.
- **AK-45** · Angenommen, ein zensierter Bereich liegt am Bildrand und der Rahmen ist an,
  wenn exportiert wird, dann ist der Schatten einfarbig — er zeigt die Umrissform des
  Bildes, nie dessen Inhalt —, und B04/AK-11 gilt für das gerahmte Ergebnis unverändert.

### Fehler und Grenzen

- **AK-46** · Angenommen, innerhalb der letzten 60 Sekunden gab es 30 Aufnahmen oder
  Sicherungen durch Agenten, wenn eine weitere angefordert wird, dann erhält der Agent „Too
  many captures — try again in <n> s", und es wird nichts aufgenommen, nichts gesichert, und
  kein Ton erklingt. Die Grenze gilt für alle verbundenen Agenten zusammen.
- **AK-47** · Angenommen, die Bildschirmaufnahme-Berechtigung fehlt, wenn ein Agent
  aufnimmt, dann erhält er „Screen Recording permission required", und das Menü zeigt den
  Warneintrag aus B15/AK-05.
- **AK-48** · Angenommen, die angefragte App läuft nicht, hat kein sichtbares Fenster oder
  steht auf der Ausschlussliste, wenn der Agent ihr Fenster oder ihre Fensterliste
  anfordert, dann erhält er in allen drei Fällen wortgleich „No capturable window found for
  '<name>'."
- **AK-49** · Angenommen, der Nutzer zieht gerade einen Bereich auf, wählt ein Fenster, hat
  die Texterkennung, die Pipette oder das Lineal offen, wenn ein Agent aufnimmt, dann wird
  die Anfrage ausgeführt, sobald der Nutzer fertig ist oder abbricht. Die Auswahl des
  Nutzers wird nicht unterbrochen, und ihre Oberfläche ist nicht im Bild des Agenten. Nach
  30 Sekunden Wartezeit erhält der Agent stattdessen „Busy — the user is making a
  selection."
- **AK-50** · Angenommen, der Bildschirm ist gesperrt oder der Bildschirmschoner läuft,
  wenn ein Agent aufnimmt, dann erhält er „Screen is locked", und es entsteht keine
  Aufnahme.
- **AK-51** · Angenommen, der Agent nennt eine Kennung, die nicht oder nicht mehr existiert,
  oder einen Namen, der nicht im Verlauf liegt, wenn er sie verwenden will, dann erhält er
  „Unknown or expired capture" beziehungsweise „Not found in screenshot history" — und
  sonst nichts.
- **AK-52** · Angenommen, eine Anfrage eines Agenten scheitert, wenn der Fehler auftritt,
  dann steht er in der Antwort an den Agenten und unter dem Subsystem
  `lu.daumedia.screensnap` in der Konsole. Eine Kurzmeldung am Bildschirm erscheint nur bei
  AK-47, weil nur dort der Nutzer handeln muss.

### Datenschutz und Missbrauchsschutz

Nach PRD gilt Stufe A, erweitert um Abschnitt 1. **Hier zusätzlich in Kraft: Abschnitt 2
und 3.** Dieses Feature eröffnet den ersten Weg, auf dem Bildinhalte die Anwendung in
Richtung eines Dritten verlassen, und die erste Stelle, an der ein anderes Programm etwas
von ihr verlangt.

- **AK-53** · Angenommen, die Anwendung wird beendet, wenn sie neu startet, dann ist keine
  ungesicherte Agentenaufnahme mehr erreichbar (AK-23), und keine liegt auf der Platte.
- **AK-54** · Angenommen, die Schnittstelle ist eingeschaltet und ein Agent verbunden, wenn
  die Netzwerkverbindungen der Anwendung aufgelistet werden (`lsof -i -a -p <pid>`), dann
  gibt es weder einen lauschenden Port noch eine Verbindung außer dem Update-Check der
  DMG-Fassung. Von einem anderen Rechner aus ist die Schnittstelle nicht erreichbar.
- **AK-55** · Angenommen, zwei Benutzer sind am selben Mac angemeldet, wenn ein Agent des
  zweiten eine Aufnahme anfordert, dann bedient ihn höchstens die Anwendung des zweiten
  Benutzers — nie die des ersten.
- **AK-56** · Angenommen, ein Agent hat aufgenommen, beschriftet und gesichert, wenn die
  Konsole nach `lu.daumedia.screensnap` gefiltert wird, dann steht dort weder Bildinhalt
  noch Anmerkungstext, noch Fenstertitel, noch Dateiname — höchstens die Art der Anfrage und
  die Art eines Fehlers.
- **AK-57** · Angenommen, der Agent verpixelt oder zeichnet einen Bereich weich und
  sichert, wenn die Datei geprüft wird, dann enthält sie die Originalpixel dieses Bereichs
  nicht (B04/AK-11).
  *Ausdrücklich nicht Teil der Zusage: Der Agent hat die unzensierte Aufnahme vorher
  erhalten. Zensur durch den Agenten schützt die Datei, nicht den Agenten.*
- **AK-58** · Angenommen, ein Agent nimmt auf, beschriftet oder sichert, wenn danach die
  Zwischenablage geprüft wird, dann ist sie unverändert.
- **AK-59** · Angenommen, der Agent nennt statt eines Verlaufsnamens einen Pfad außerhalb
  des Verlaufsordners — absolut, mit `../` oder über einen symbolischen Link —, wenn er ihn
  öffnen will, dann erhält er „Not found in screenshot history", und keine Datei wird
  gelesen.
- **AK-60** · Angenommen, der Agent schickt einen Anmerkungstext über 500 Zeichen oder mehr
  als 50 Anmerkungen in einer Anfrage, wenn sie eingeht, dann erhält er die Meldung aus
  AK-29 mit der jeweiligen Grenze, und es entsteht kein Ergebnis.
- **AK-61** · Angenommen, Feature 17 ist ausgeliefert, wenn die Datenschutzseite der
  Website (`web/app/privacy/`) gelesen wird, dann steht dort, dass die Anwendung Aufnahmen
  auf Anforderung an einen vom Nutzer verbundenen Agenten übergibt, dass diese Schnittstelle
  standardmäßig aus ist, dass der Agent erhaltene Bilder selbst aufbewahren kann und dass
  für alles Weitere der Anbieter des Agenten verantwortlich ist.

**Der Katalog, Frage für Frage:**

| Abschnitt | Antwort |
|---|---|
| 1 · Personenbezogene Daten | Bildschirminhalte können alles enthalten (PRD, *Datenschutz*). Ungesicherte Agentenaufnahmen liegen nur im Speicher, höchstens zehn, bis zum Beenden (AK-23, AK-53); gesicherte folgen den Regeln des Verlaufs (B09). Logs: AK-56 |
| 2 · Externe Dienste | Die Anwendung überträgt nichts (AK-54). Der Agent überträgt, was er erhält, an seinen Anbieter — Training, Standort und Vertrag dort liegen außerhalb der Anwendung und beim Nutzer. Offengelegt in AK-05 und AK-61. Was vorher entfernt werden kann: Ausschlussliste (AK-02), Fenstertitel fremder Programme (AK-15). Zensur schützt nur die Datei (AK-57) |
| 3 · Zugriff | Aus bis zur Freigabe (AK-03, AK-09) · nur lokal und nur derselbe Benutzer (AK-54, AK-55) · Ausschlussliste ohne Umgehung und ohne Auskunft (AK-48) · Verlauf nur innerhalb des Ordners (AK-59) · fremde Kennung (AK-51) · kein Löschen (AK-35). Rollen gibt es nicht |
| 4 · Missbrauch und Kosten | Grenze 30 pro Minute für Aufnahmen und Sicherungen (AK-46), Eingabegrenzen (AK-60). Geld kostet ein Aufruf nicht — die Grenze schützt Platte und Aufmerksamkeit. Uploads: trifft nicht zu, weil der Agent keine Dateien einbringt; gelesen wird nur aus dem Verlaufsordner |
| 5 · Löschen und Auskunft | Trifft in Stufe A nur als Löschpfad zu: Gesicherte Dateien löscht der Nutzer im Verlauf (B09), ungesicherte verschwinden beim Beenden (AK-53), Schalter und Rahmenwerte setzt *Reset All Preferences* zurück (AK-40). Keine Konten, keine Auskunft |
| 6 · Geheimnisse | Trifft nicht zu, weil die Schnittstelle keinen Schlüssel und keine Anmeldung kennt. Ihr Schutz sind der Schalter, die Benutzergrenze des Systems und die Sichtbarkeit (AK-10 bis AK-12). **Daraus folgt eine Einschränkung, die ausdrücklich benannt wird:** Solange der Schalter an ist, kann jedes Programm dieses Benutzers über die Anwendung aufnehmen — auch eines, dem macOS die Bildschirmaufnahme selbst nie erlaubt hat. Offengelegt in AK-05, entschieden in OF-02 |

## Edge Cases

- **EC-01** · Zwei Agenten gleichzeitig verbunden → beide werden bedient, Anfragen
  nacheinander; die Grenze aus AK-46 gilt gemeinsam; das Menü zeigt „Agents connected (2)".
- **EC-02** · Der Agent nennt ein Fenster über seine Kennung, das inzwischen minimiert ist
  oder in einem anderen Space liegt → „Window '<title>' is minimized or on another Space."
  Der Titel ist einer, den der Agent aus AK-15 ohnehin kennt. Beide Fälle teilen sich die
  Meldung, weil macOS sie nicht verlässlich unterscheidet (OF-06). Nennt er nur die App und
  hat sie kein sichtbares Fenster, gilt AK-48.
- **EC-03** · Das Fenster ist verdeckt → es wird vollständig aufgenommen, wie im
  Fenstermodus von B01.
- **EC-04** · Display zwischen Liste und Aufnahme abgesteckt → „Display <n> not found."
- **EC-05** · Rechteck liegt vollständig außerhalb des Displays → „Region is outside display
  <n>." Rechteck kleiner als 4 × 4 Punkte → „Region is too small (minimum 4 × 4 pt)", wie
  B01/AK-07.
- **EC-06** · Volle Auflösung übersteigt die Bildgrenze des Agenten → die Anwendung liefert
  trotzdem; der Agent kann die verkleinerte Fassung anfordern.
- **EC-07** · Die laufende Anwendung selbst → ihre eigenen Fenster sind nie aufnehmbar
  (Regel aus B01). Eine zweite, gerade in Entwicklung befindliche Fassung ist ein anderes
  Programm und aufnehmbar wie jedes andere.
- **EC-08** · Der Nutzer löscht ein Verlaufsbild, nachdem der Agent die Liste erhalten
  hat → AK-51.
- **EC-09** · Eine Datei im Verlaufsordner ist kein Bild → „Not an image."
- **EC-10** · Zwei Sicherungen in derselben Millisekunde → zwei Dateien, Zählnummer nach
  B09/AK-07.
- **EC-11** · Verlaufsordner nicht beschreibbar → „Could not save to screenshot history"
  an den Agenten, Konsole nach AK-52; die Aufnahme bleibt über ihre Kennung erreichbar.
- **EC-12** · Der Nutzer ändert die Ausschlussliste während einer Agentensitzung → gilt ab
  der nächsten Anfrage.
- **EC-13** · Anmerkungstext mit Emoji oder rechts-nach-links-Schrift → dargestellt wie mit
  dem Textwerkzeug des Editors.
- **EC-14** · Die Grenze aus AK-46 ist erreicht, während eine Anfrage nach AK-49 wartet →
  gezählt wird beim Ausführen, nicht beim Eingang.
- **EC-15** · Die Anwendung soll nach AK-08 starten, ist aber nach 5 Sekunden nicht
  erreichbar → „Mika+ScreenSnap did not start. Open it once from the Applications folder."
  (OF-08).

## Offene Fragen

Keine offen. OF-01 bis OF-04 beantwortete der Entwurf, OF-05 bis OF-08 gab er zurück; alle
am 2026-09-28 vom Autor entschieden. Begründungen in `design.md`, Abschnitt *Die offenen
Fragen der Spec*.

| Frage | Entscheidung | Datum |
|---|---|---|
| OF-01 · Welche sechs Farbverläufe? | Teal (Standard), Ozean, Violett, Abendrot, Graphit, Nebel — Werte in `design.md` | 2026-09-28 |
| OF-02 · Soll die Schnittstelle prüfen, wer anfragt? | nein — der Aufrufer des Helfers ist mit öffentlichen Schnittstellen nicht verlässlich bestimmbar; der Schalter bleibt die Grenze, die Einschränkung steht in AK-05 | 2026-09-28 |
| OF-03 · Trägt die Store-Fassung die Schnittstelle? | technisch ja; gebaut wird für beide Ausgaben, **eingereicht wird die Store-Fassung mit 17 erst nach Annahme der ersten Einreichung aus Feature 16** | 2026-09-28 |
| OF-04 · Bleibt „Data Not Collected"? | ja; die Übergabe an den Agenten steht in den Prüfungshinweisen des Store-Eintrags | 2026-09-28 |
| OF-05 · Gilt AK-14 auch für den Agenten? | nein — AK-14 und AK-61 präzisiert | 2026-09-28 |
| OF-06 · Minimiert und anderer Space getrennt melden? | nein — gemeinsame Meldung, EC-02 und EC-03 angepasst | 2026-09-28 |
| OF-07 · In welchem Bildraum liegen Anmerkungskoordinaten? | der Agent nennt die Bildgröße (Vorschau oder Original), Ursprung oben links — AK-24 angepasst | 2026-09-28 |
| OF-08 · Was, wenn der Autostart scheitert? | Meldung nach 5 Sekunden — EC-15 | 2026-09-28 |

## Decision Log

| # | Frage | Entscheidung | Begründung |
|---|---|---|---|
| 1 | Wie weit folgt 17 dem Vorbild Moonjar? (OF-11 im PRD) | Kern plus Präsentationsrahmen | der Rahmen ist das eine Stück, das eine Aufnahme ohne zweites Programm vorzeigbar macht; Mockups, Effekte und Video wären ein zweites Produkt |
| 2 | Häufigster Weg | Agent prüft UI beim Bauen | bestimmt alles Weitere: kein Editor, keine Datei, verkleinerte Rückgabe, Antwort unter 2 s |
| 3 | Was darf der Agent aufnehmen? | Fenster, Vollbild, Bereich, Verlaufsbilder | alle Wege, die der Nutzer auch hat, außer der Mausauswahl |
| 4 | In welcher Ausgabe? | DMG und App Store | Store-Einreichung mit 17 erst nach Annahme von 16 (OF-03) |
| 5 | Editor bei Agentenaufnahmen? | nie | er würde der App, die gerade geprüft wird, bei jeder Aufnahme den Fokus nehmen |
| 6 | Woran merkt der Nutzer eine Agentenaufnahme? | Markierung am Menüleistensymbol, Menüeintrag, Auslöseton | eine Kurzmeldung je Aufnahme wäre in einer Prüfschleife eine Meldung alle paar Sekunden |
| 7 | Wer benutzt den Rahmen? | Agent und Editor, beide in 17 | derselbe Rahmen auf zwei Wegen; getrennt spezifiziert liefen zwei Fassungen auseinander. Berührt B03 |
| 8 | Anfrage bei beendeter Anwendung | Anwendung startet selbst, ohne Fenster | der Agent soll nicht auf den Nutzer warten müssen |
| 9 | Wohin mit Agentenaufnahmen? | nur auf Auftrag in den Verlauf | Prüfaufnahmen würden den Verlauf mit Dutzenden Bildern je Sitzung füllen |
| 10 | Auflösung für den Agenten | längere Kante höchstens 1600 px, volle auf Anforderung | Modelle verkleinern größere Bilder ohnehin; gesicherte Dateien haben immer volle Auflösung |
| 11 | Werkzeuge des Agenten | alle Anmerkungswerkzeuge einschließlich Zensieren | so kann der Agent sensible Stellen unkenntlich machen, bevor er sichert — mit der Grenze aus AK-57 |
| 12 | Verlaufsbild bearbeitet und gesichert | neue Datei, Original unberührt | ein Agent kann so nichts vom Nutzer zerstören |
| 13 | Freigabe | Schalter, Standard aus | wer die App nur für Screenshots nutzt, hat keine offene Schnittstelle |
| 14 | Darf der Agent löschen? | nein | der Löschpfad existiert bereits beim Nutzer (B09) |
| 15 | Grenze | 30 pro Minute, für Aufnahmen **und Sicherungen**, alle Agenten zusammen | alle zwei Sekunden eine Aufnahme reicht jeder Prüfschleife; Sicherungen zählen mit, weil „Verlaufsbild öffnen, sichern" sonst unbegrenzt Dateien schriebe |
| 16 | Antwort bei ausgeschlossener App | wortgleich wie „nicht gefunden" | der Agent erfährt nichts über die Liste |
| 17 | Fensterliste | Titel nur der angefragten App | Titel können sensibel sein und gehen an den Anbieter des Agenten |
| 18 | Nutzer wählt gerade selbst aus | Agent wartet höchstens 30 s | die Auswahl des Nutzers hat Vorrang und darf nie in einer Agentenaufnahme landen |
| 19 | Einrichtung | fertiger Befehl zum Kopieren in den Einstellungen | Einrichtung ohne Dokumentation |
| 20 | Bestandteile des Rahmens | Hintergrund einfarbig und als Verlauf, Innenabstand, Ecken, Schatten | — |
| 21 | Rahmen im Editor | aus bei jedem Bild, zuletzt benutzte Werte gemerkt | ein Rahmen, der ungefragt erscheint, würde Alltagsscreenshots verändern |
| 22 | Rahmen über den Agenten | frei in denselben Grenzen, sonst Standardwerte | das Ergebnis eines Agenten soll nicht davon abhängen, was der Nutzer zuletzt im Editor eingestellt hat |
| 23 | Neue Anmerkungen zu derselben Aufnahme | ersetzen die vorherigen | der Agent korrigiert, ohne dass es ein Rückgängig braucht; die Aufnahme bleibt unverändert |
| 24 | Wie lange bleiben ungesicherte Aufnahmen erreichbar? | die zehn jüngsten, bis zum Beenden | hält den Speicher begrenzt und lässt nichts auf der Platte |
| 25 | Wohin mit Fehlern von Agentenanfragen? | in die Antwort und die Konsole; Kurzmeldung nur bei fehlender Berechtigung | die Regel „Fehler müssen sichtbar sein" ist erfüllt, weil der Agent sie im Chat zeigt; nur die Berechtigung verlangt eine Handlung des Nutzers |
| 26 | Transparenter Hintergrund im JPEG | weiß | JPEG kennt keine Transparenz; weiß ist die übliche Erwartung |
| 27 | Zwischenablage durch den Agenten | nein | sie gehört dem Nutzer; ein Agent würde deren Inhalt ungefragt ersetzen |
| 28 | Unzulässige Werte | abweisen mit Nennung der Grenze, nie still korrigieren | ein Agent, der eine Fehlermeldung bekommt, korrigiert sich; einer, dessen Wert still verändert wird, merkt es nie |

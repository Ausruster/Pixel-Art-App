# Pixelwerk

**Pixel Art zeichnen auf Tablet und PC. Kostenlos, ohne Werbung, ohne Konto.**

Pixelwerk läuft komplett im Browser und lässt sich wie eine App installieren. Gebaut für Sprites, Kacheln (Tiles) und kleine Animationen, zum Beispiel für ein eigenes Pixel-RPG.

### ▶ [App öffnen: ausruster.github.io/Pixel-Art-App](https://ausruster.github.io/Pixel-Art-App/)

<img src="docs/ansicht.png" alt="Pixelwerk auf dem Tablet im Querformat" width="100%">

---

## Inhalt

1. [Installieren](#installieren)
2. [Die Oberfläche](#die-oberfläche)
3. [Werkzeuge](#werkzeuge)
4. [Zeichnen mit Stift und Fingern](#zeichnen-mit-stift-und-fingern)
5. [Auswahl, Kopieren, Drehen](#auswahl-kopieren-drehen)
6. [Ebenen und Frames (Animation)](#ebenen-und-frames-animation)
7. [Farben und Paletten](#farben-und-paletten)
8. [Vorlage zum Abpausen](#vorlage-zum-abpausen)
9. [Kacheln für Spiele](#kacheln-für-spiele)
10. [Speichern, Exportieren, Importieren](#speichern-exportieren-importieren)
11. [Vom Tablet auf den PC](#vom-tablet-auf-den-pc)
12. [Tastenkürzel am PC](#tastenkürzel-am-pc)
13. [Gut zu wissen](#gut-zu-wissen)

---

## Installieren

Einmal installieren, danach startet Pixelwerk über ein eigenes Symbol, auch ohne Internet.

<img src="docs/qr.png" alt="QR-Code zur App" width="180" align="right">

**Tablet oder Handy**

1. QR-Code scannen oder den Link oben öffnen.
2. **Android (Chrome):** Menü ⋮ › *App installieren* oder *Zum Startbildschirm hinzufügen*.
   **iPad / iPhone (Safari):** Teilen-Symbol › *Zum Home-Bildschirm*.
3. Ab jetzt über das Schwert-Symbol starten.

**PC (Chrome oder Edge)**

1. Link öffnen.
2. Rechts in der Adressleiste auf das Installieren-Symbol klicken.
   Alternativ: **Chrome** ⋮ › *Streamen, speichern und teilen* › *Seite als App installieren*, **Edge** … › *Apps* › *Diese Website als App installieren*.
3. Pixelwerk liegt danach im Startmenü und lässt sich an die Taskleiste anheften.

**Updates** kommen automatisch: App schließen und neu öffnen. Welche Version läuft, steht oben in der Hilfe (**?**). Hängt noch eine alte Version, am PC einmal **Strg + Umschalt + R** drücken.

---

## Die Oberfläche

| Bereich | Was dort ist |
|---|---|
| **Oben** | Projekte, Farbfeld ein/aus, Rückgängig/Wiederholen, Zoom, Raster, Kachel-Vorschau, Hintergrund, Vorlage, Finger-Modus, Speichern, Export, Hilfe |
| **Links** | Werkzeuge und Schalter |
| **Mitte** | Die Leinwand |
| **Rechts** | Farbe, Palette, Ebenen. Lässt sich über das Farbfeld in der Werkzeugleiste einklappen |
| **Unten** | Frames für Animationen, Zwiebelhaut, Vorschau, FPS |

Im Hochformat oder auf kleinen Tablets wird die obere Leiste automatisch schlanker, Farben und Ebenen fahren dann von rechts herein.

<img src="docs/hochformat.png" alt="Pixelwerk im Hochformat" width="320">

---

## Werkzeuge

<img src="docs/werkzeuge.png" alt="Werkzeugleiste" width="58" align="left" hspace="16">

| Symbol | Werkzeug | Taste |
|---|---|---|
| Stift | Malt Pixel in der aktuellen Farbe | B |
| Radierer | Löscht Pixel | E |
| Farbeimer | Füllt eine zusammenhängende Fläche | G |
| Pipette | Nimmt eine Farbe von der Leinwand auf | I |
| Linie | Gerade Linie | L |
| Rechteck | Rechteck, auf Wunsch gefüllt | R |
| Ellipse | Kreis oder Ellipse, auf Wunsch gefüllt | O |
| Kreuz | Verschiebt die ganze Ebene, mit Auswahl nur die Auswahl | M |
| Lasso | Freie Auswahl | S |
| Gestricheltes Quadrat | Rechteck-Auswahl | Q |
| Farbfeld | Klappt Farben und Ebenen ein und aus | |
| 1px | Pinselgröße 1 bis 4 | [ ] |
| Stift mit Blitz | **Quick Erase** an/aus (siehe unten) | X |
| Treppe | **Pixel-perfekt:** keine doppelten Ecken in 1-Pixel-Linien | |
| Volles Quadrat | Formen gefüllt zeichnen | |
| Pfeile ↔ ↕ | Spiegeln links/rechts und oben/unten beim Malen | |
| Quadrat mit Rand | **Outline** um alles auf der Ebene | K |

<br clear="left">

### Quick Erase

Ist der Schalter an, löscht der Stift einen Pixel, der **schon genau deine Farbe** hat. Nochmal tippen malt ihn wieder. Ziehst du dabei, löscht der Strich nur Pixel in genau dieser Farbe, alles andere bleibt stehen. Ist der Schalter aus, malt der Stift immer.

### Outline

Zieht einen 1-Pixel-Rand in der aktuellen Farbe um alles, was auf der aktiven Ebene gemalt ist (mit Auswahl nur um die Auswahl). Danach unten wählen: **ohne Ecken** (klassisch) oder **mit Ecken**, **nur dieser Frame** oder **alle Frames**. Eine andere Farbe antippen färbt die Outline sofort um. **Fertig** übernimmt sie.

---

## Zeichnen mit Stift und Fingern

- **Stift malt.** Sobald ein Stift erkannt wird, schalten die Finger automatisch auf *nur bewegen*. Die aufgelegte Hand stört dann nicht.
- **Zwei Finger:** zoomen und verschieben.
- **Zwei Finger kurz tippen:** Rückgängig.
- Der Knopf mit der Hand oben schaltet zwischen **Finger malt** und **Finger schiebt** um (orange = schiebt).
- Striche, die neben der Leinwand anfangen, werden ignoriert.

---

## Auswahl, Kopieren, Drehen

<img src="docs/auswahl.png" alt="Auswahl mit dem Lasso, angehoben und um 30 Grad gedreht" width="100%">

1. Mit **Lasso** (frei) oder **Rechteck-Auswahl** markieren. Die Auswahl ist pixelgenau: jeder Pixel, den die Lasso-Linie auch nur streift, gehört dazu. Beim Ziehen siehst du die Kästchen schon eingefärbt.
2. Unten erscheint eine Leiste: **Bewegen / Drehen**, **Kopieren**, **Ausschneiden**, **Löschen**, **Aufheben**.
3. **In die Auswahl tippen und ziehen** verschiebt sie direkt.
4. Ist sie angehoben, kannst du sie **um 10° oder 90° drehen** und **spiegeln**. Gedreht wird immer vom Original aus, hin und her drehen kostet also keine Qualität. **Fertig** setzt das Stück fest, **Verwerfen** macht alles rückgängig.

**Zwischen Ebenen und Frames kopieren:** Kopieren, dann zu einer anderen Ebene oder einem anderen Frame wechseln, **Einfügen**. Das Stück liegt an derselben Stelle wie im Original, ideal für Animationen. Kopiert wird immer aus der aktiven Ebene.

---

## Ebenen und Frames (Animation)

**Ebenen** (rechts): neue Ebene, kopieren, nach oben/unten, leeren, löschen. Das Auge blendet aus. Ein zweites Tippen auf die aktive Ebene benennt sie um.

**Frames** (unten): neuer leerer Frame, Frame kopieren, löschen, nach links/rechts schieben.

- **Zwiebel:** zeigt den vorigen Frame durchscheinend, damit du die nächste Bewegungsphase darauf aufbauen kannst.
- **Vorschau:** spielt die Animation in einer kleinen Box ab. Die Geschwindigkeit stellst du mit **FPS** ein.

---

## Farben und Paletten

- Das große Farbfeld öffnet die Farbauswahl, daneben kann man einen Hex-Wert wie `#3e8948` eintippen.
- Unter dem Farbfeld stehen die zuletzt benutzten Farben.
- **Palette laden…** bietet Endesga 32, PICO-8, Sweetie 16 und Graustufen.
- **Farbe dazu** fügt die aktuelle Farbe zur Palette hinzu, **Entfernen** schaltet in den Löschmodus.
- **Aus Datei** lädt Paletten aus
  `.gpl` (GIMP, Lospec, Aseprite), `.hex` (Lospec), `.txt` (Paint.NET), `.pal` (JASC), `.json` (Pixelorama) oder einem **Bild** (z. B. Paletten-PNG von Lospec). Ersetzen oder anhängen, Rückgängig geht.

---

## Vorlage zum Abpausen

1. Oben auf **Vorlage** tippen und ein Bild wählen. Es liegt halbtransparent über der Leinwand.
2. Im Anpassen-Modus (blauer Rahmen) ziehst du es an die richtige Stelle und änderst die Größe mit **−10 % / −1 % / +1 % / +10 %**, **1:1** oder **Einpassen**. **Scharf** zeigt die Pixel der Vorlage kantig.
3. **Pixelgenau** (im Regler-Menü daneben): Ist die Vorlage eine vergrößerte Pixel-Grafik, gibst du den Faktor ein (z. B. 4), dann passt jeder Vorlage-Pixel genau auf ein Kästchen.
4. Danach blendet der **Vorlage-Knopf** (Taste **V**) sie mit einem Tippen aus und ein, ohne dass sie verrutscht.

Die Vorlage wird weder gespeichert noch exportiert.

---

## Kacheln für Spiele

- **Raster:** feines Pixelraster ab etwa 6-fachem Zoom, dazu kräftige Linien im Kachel-Raster des Projekts. Das Raster stellst du unter **Projekte › Größe und Raster** ein. Bei neuen Projekten entspricht es der gewählten Größe.
- **Kachel-Vorschau:** zeigt die Zeichnung 3 × 3 wiederholt. Wer über den Rand malt, landet auf der gegenüberliegenden Seite. So entstehen nahtlose Boden- und Wandkacheln.
- **Hintergrund:** Schachbrett (folgt den Pixeln), Hell oder Dunkel.

---

## Speichern, Exportieren, Importieren

**Speichern** passiert automatisch kurz nach jeder Änderung. Der Disketten-Knopf (Strg+S) speichert sofort, ein oranger Punkt darauf heißt: noch nicht gespeichert. Alle Projekte findest du unter **Projekte** (öffnen, umbenennen, kopieren, löschen).

<img src="docs/export.png" alt="Export-Fenster mit Spritesheet-Vorschau" width="100%">

**Export**

| Option | Ergebnis |
|---|---|
| **Aktueller Frame** | ein PNG des gerade sichtbaren Frames |
| **Alle Frames (Spritesheet)** | ein PNG mit allen Frames nebeneinander (Frames pro Zeile einstellbar). Das ist das übliche Format für Spiele |
| **Projektdatei** | `.pixelwerk.json` mit allen Ebenen und Frames, zum Weiterarbeiten auf einem anderen Gerät |

Für Spiele immer **1× (Original)** wählen, das Spiel skaliert selbst. Der Dateiname enthält Frame-Anzahl und Größe, z. B. `Held_Lauf_sheet_6f.png`.

**Import** (unter **Projekte**)

- **Bild oder Spritesheet:** als neues Projekt (bei Spritesheets die Frame-Breite angeben) oder in die aktuelle Ebene.
- **Projekt öffnen:** `.pixelwerk.json` oder **`.pxo` aus Pixelorama** (ab Version 1.0). Übernommen werden Pixel-Ebenen, Frames, Sichtbarkeit, FPS und Projektpalette.

**Weiter in Pixelorama:** Spritesheet in 1× exportieren, in Pixelorama importieren und als Spritesheet mit der angezeigten Anzahl Frames laden.

Größe: höchstens 256 × 256 Pixel, 32 Ebenen, 256 Frames.

---

## Vom Tablet auf den PC

Die App auf dem Tablet und die App am PC haben **getrennte Speicher**. So kommen Bilder und Projekte rüber:

1. **Export** öffnen und **Teilen / An PC senden** tippen.
2. Im Teilen-Menü des Tablets das Ziel wählen:
   - **Quick Share** (Android): direkt per WLAN/Bluetooth an den PC. Am PC einmalig *Quick Share für Windows* von Google installieren. Die Datei landet im Download-Ordner.
   - **Google Drive / OneDrive** oder **Mail an dich selbst**.
3. Am PC die Projektdatei unter **Projekte › Projekt öffnen** laden, PNGs direkt verwenden.

---

## Tastenkürzel am PC

| Taste | Aktion |
|---|---|
| B, E, G, I, L, R, O, M, S, Q | Werkzeuge (siehe oben) |
| [ und ] | Pinsel kleiner / größer |
| X | Quick Erase an/aus |
| K | Outline |
| V | Vorlage ein/aus |
| # | Raster an/aus |
| 0, +, − | Einpassen, Zoom |
| ← → | Vorheriger / nächster Frame (bei Vorlage-Anpassung: Vorlage verschieben) |
| Strg+Z / Strg+Y | Rückgängig / Wiederholen |
| Strg+C / X / V | Kopieren / Ausschneiden / Einfügen |
| Strg+A | Alles auswählen |
| Strg+S | Speichern |
| Entf | Auswahl löschen |
| Enter / Esc | Fertig / Abbrechen |
| Alt + Klick | Farbe aufnehmen |
| Mausrad | Zoomen |
| Mausrad drücken | Radieren, egal welches Werkzeug aktiv ist |
| Rechte Maustaste oder Leertaste | Ansicht verschieben |

---

## Gut zu wissen

- **Deine Bilder bleiben auf deinem Gerät.** Pixelwerk hat keinen Server und kein Konto. Projekte liegen im Speicher des Browsers bzw. der installierten App.
- **Sichern:** Wird die App vom Startbildschirm gelöscht oder werden die Browserdaten geleert, können die Projekte weg sein. Wichtige Sachen ab und zu über **Export › Projektdatei** sichern.
- Die Schrift „Pixelify Sans“ wird beim ersten Start von Google Fonts geladen. Sonst gehen keine Daten nach außen.
- Fehler gefunden oder einen Wunsch? Gerne als [Issue](https://github.com/Ausruster/Pixel-Art-App/issues) melden.

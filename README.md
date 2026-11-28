# Staffel-Startplaner

Ein kleiner Planer für Staffelläufe auf der Bahn. Du trägst Namen und Teilstrecken ein, und die Grafik zeigt sofort, an welcher Stelle der Bahn jeder Läufer startet.

Der Planer ist **eine einzige HTML-Datei** ([`index.html`](index.html)). Sie braucht keine Installation, keinen Server und kein Internet und läuft in jedem aktuellen Browser auf Handy, Tablet und PC.

![Staffel-Startplaner: Bahngrafik mit Startpunkten](docs/screenshot.png)

## Starten

1. [`index.html`](index.html) herunterladen (auf GitHub: Datei öffnen, dann *Download raw file*).
2. Die Datei im Browser öffnen, per Doppelklick oder über „Öffnen mit …“.
3. Fertig, ab jetzt geht alles auch offline.

> Optional: Wenn GitHub Pages für dieses Repository aktiviert ist, läuft der Planer auch direkt im Browser unter `https://fischerkai.github.io/staffellaufplaner/`.

## So wird gerechnet

| Wert | Bedeutung |
|---|---|
| **Start nach** | Summe aller Teilstrecken vor diesem Läufer. L1 startet immer bei 0 m. |
| **Runde** | In welcher Runde der Läufer startet: abgerundet (Start nach ÷ Bahnlänge) + 1 |
| **Bahnposition** | Stelle innerhalb der aktuellen Runde: Rest von Start nach ÷ Bahnlänge. 0 m ist die Start-/Ziellinie. |
| **Übergabe bei** | Bahnposition, an der dieser Läufer an den nächsten übergibt |

Gerechnet wird ungerundet. Angezeigt werden höchstens zwei Nachkommastellen.

**Beispiel** (400-m-Bahn, 1.500 m): Die Teilstrecken 50, 150, 200, 150, 200, 150, 200, 200 und 200 m ergeben die Startpunkte aus dem Bild oben. L4 startet nach 400 m, also in Runde 2 wieder an der Startlinie.

## Optionen

### Bahngrafik und Start-/Ziellinie
- Die Grafik zeigt die Bahn mit Laufrichtung (gegen den Uhrzeigersinn). Jede eingekreiste Läufernummer zeigt mit einer Linie auf ihren Startpunkt.
- Starten mehrere Läufer an derselben Stelle, werden ihre Nummern nebeneinander aufgefächert.
- **Die Start-/Ziellinie lässt sich verschieben.** Entweder den dunklen Griff an der Linie in der Grafik entlang der Bahn ziehen, oder unter der Grafik die Position in Metern eintippen bzw. mit dem Regler einstellen. 0 m ist der Beginn der unteren Geraden. Alle Startpunkte wandern mit, und die Bahnposition in der Ableseliste bleibt auf die Linie bezogen.

### Gesamtstrecke und Status
Die Karte „Gesamtstrecke“ zeigt die Summe aller Teilstrecken und vergleicht sie mit der Zielstrecke:

| Farbe | Bedeutung |
|---|---|
| 🟩 Grün | **Ziel erreicht**: Die Summe entspricht genau der Zielstrecke. |
| 🟨 Gelb | **Noch X m bis zum Ziel**: Es fehlen Meter. |
| 🟥 Rot | **X m zu viel**: Die Summe ist länger als die Zielstrecke. |

### Einstellungen
- **Bahnlänge (m)**: Standard 400 m, frei einstellbar (z. B. 200 m für die Halle).
- **Anzahl Läufer**: 1 bis 30. Neue Läufer werden unten angehängt, überzählige entfernt.
- **Zielstrecke (m)**: Gesamtstrecke der Staffel, Standard 1.500 m.

### Namen und Teilstrecken

<img src="docs/handy-eingabe.png" alt="Eingabe von Namen und Teilstrecken auf dem Handy" width="320" align="right">

- Jeder Läufer hat eine eigene Karte mit seiner Farbe und Nummer (L1, L2, …).
- **Name**: frei wählbar. Leer bleibt „Läufer N“.
- **Teilstrecke**: in Metern eintippen oder mit dem **Schieberegler** einstellen. Regler und Zahl sind gekoppelt: Tippen bewegt den Regler, Schieben ändert die Zahl.
  - Der Regler geht von **50 bis 500 m in 10-m-Schritten**.
  - Andere Werte (z. B. 20 m, 133 m oder 730 m) kann man jederzeit eintippen. Der Regler steht dann am Anfang bzw. am Ende.
- Fehlende oder ungültige Teilstrecken werden rot markiert und oben als Hinweis aufgelistet.

<br clear="right">

### Ableseliste

![Ableseliste](docs/ableseliste.png)

Die Tabelle fasst pro Läufer Teilstrecke, Start nach, Runde, Bahnposition und Übergabe zusammen. Sie ist zum Ablesen an der Bahn gedacht.

### Druckansicht
Der Knopf **„Druckansicht öffnen“** öffnet den Druckdialog des Browsers. Gedruckt werden Titel, Gesamtstrecke, Bahngrafik und Ableseliste auf einer A4-Seite, ohne Eingabefelder. Über den Druckdialog lässt sich die Seite auch als PDF speichern.

### Speichern, Aufstellungen, Export und Import
- **Automatisch:** Alle Eingaben (inklusive Position der Start-/Ziellinie) werden im Browser gemerkt und sind beim nächsten Öffnen wieder da.
- **Aufstellungen speichern:** Name eingeben und *Speichern*. Gespeicherte Aufstellungen lassen sich mit *Laden* wiederherstellen oder mit *Löschen* entfernen. Gleicher Name heißt überschreiben.
- **Als Datei exportieren:** Lädt eine `staffel-aufstellungen.json` mit der aktuellen Eingabe und allen Aufstellungen herunter, als Sicherung oder zum Übertragen auf ein anderes Gerät.
- **Datei importieren:** Liest eine solche JSON-Datei wieder ein.
- **Auf Beispiel zurücksetzen:** Stellt die Beispielaufstellung wieder her.

> Hinweis: Der Browser-Speicher gehört zum jeweiligen Browser und Gerät. Auf dem iPhone merkt sich die reine Dateivorschau (z. B. in der Dateien-App) die Eingaben eventuell nicht. Dann die Datei in Safari öffnen oder Export und Import nutzen.

## Technik

- Reines HTML, CSS und JavaScript in einer Datei, ohne externe Bibliotheken, Schriften oder Netzwerkzugriffe
- Grafik als SVG, die bei jeder Änderung neu gezeichnet wird
- Speicherung über `localStorage`

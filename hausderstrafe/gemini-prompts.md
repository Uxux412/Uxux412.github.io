# Haus der Strafe – Gemini-Prompts für die Grafiken

Das Haus der Strafe ist jetzt eine JVA. Die Hauptfigur ist ein Sträfling, verurteilt wegen Bankraub. Er ist erfunden und kein Porträt von Maik I.

**Rahmen:** Du bist Sträfling KBS001, verurteilt wegen Bankraub. Heute ist Entlassungstag. Das Tor öffnet sich erst, wenn du in sechs Gebäuden verstanden hast, warum es Strafe gibt.

| Gebäude | Raum im alten Spiel | Thema |
|---|---|---|
| 1 Aufnahme | Eingangshalle | Strafbedürfnis |
| 2 Zellentrakt | Raum der Vergeltung | Kant, Hegel |
| 3 Sicherheitszentrale | Raum der Abschreckung | Feuerbach, Prävention |
| 4 Werkstatt | Werkstatt | Liszt, Täter-Opfer-Ausgleich |
| 5 Gericht | Gerichtssaal | § 46 StGB |
| 6 Kapelle | Kapelle | Bibel |
| Tor | Haustür | Lösungswort STRAFE |

## So geht's

1. Alle Bilder im **selben Gemini-Chat** erzeugen, dann bleibt der Stil gleich.
2. Zuerst den Stilsatz schicken, danach die Prompts der Reihe nach.
3. Bilder mit Schrift, Menschen (außer Figur und Lernbildern) oder Streifenkleidung neu erzeugen lassen.
4. Bilder unter diesen Namen hochladen (Ordner `hausderstrafe/bilder/`): `figur.png`, `gelaende.png`, `raum-aufnahme.png`, `raum-zellentrakt.png`, `raum-sicherheit.png`, `raum-werkstatt.png`, `raum-gericht.png`, `raum-kapelle.png`, `raum-tor.png`, `lernbild-gericht.png`, `lernbild-kapelle.png`. Laufwege und Klickflächen passe ich dann an die Bilder an.

## 0 · Stilsatz (zuerst schicken)

```
Für alle folgenden Bilder gilt: Pixel-Art im Stil eines Game-Boy-Advance-Rollenspiels (wie Pokémon Smaragd), kräftige, saubere Farben, klare dunkle Umrisse, keine Unschärfe. Keine Schrift, keine Buchstaben, keine Zahlen, keine Logos, keine Wappen, keine Flaggen. Kein Rahmen um das Bild.
```

## 1 · Spielfigur (figur.png)

```
Erstelle ein Spritesheet für ein 2D-Spiel: dieselbe Figur 16-mal in einem Raster aus 4 Spalten und 4 Zeilen. Alle Felder gleich groß, die Figur in jedem Feld mittig und gleich groß, die Füße immer auf derselben Höhe.
Figur: ein Sträfling in einem deutschen Gefängnis, verurteilt wegen Bankraub. Erfundene Figur, kein echter Mensch. Mann um die 45, kurze graumelierte Haare, Dreitagebart, nachdenkliches, ernstes Gesicht. Kleidung: schlichte blaue Anstaltskleidung (hellblaues Arbeitshemd, dunkelblaue Arbeitshose), graue Turnschuhe. In der linken Hand eine braune Pappmappe, seine Gerichtsakte.
Ausdrücklich keine gestreifte Kleidung, keine Nummer auf der Kleidung, keine Handschellen, keine Ketten, keine Tattoos, keine Maske, keine Waffe, kein Geldsack.
Zeile 1: läuft nach unten auf den Betrachter zu, 4 Laufphasen.
Zeile 2: läuft nach oben vom Betrachter weg (Rückenansicht), 4 Laufphasen.
Zeile 3: läuft nach rechts (Seitenansicht), 4 Laufphasen.
Zeile 4, von vorn: 1 ruhig stehen, 2 auf die Armbanduhr schauen, 3 in der aufgeschlagenen Mappe lesen, 4 jubeln mit hochgerissener Faust.
Hintergrund: reines, flaches Grün (#00FF00), ohne Schatten, ohne Bodenlinie. Hochformat, etwa 2:3.
```

## 2 · Gelände der JVA (gelaende.png)

```
Draufsicht von schräg oben (wie die Oberwelt in Pokémon) auf das Gelände eines modernen deutschen Gefängnisses. Querformat 16:9, das Bild ist bis an alle Ränder gefüllt.
Rundherum eine hohe, glatte graue Betonmauer mit runder Mauerkrone. Kein Stacheldraht, keine Wachtürme.
Genau in der Bildmitte verläuft ein breiter, heller Pflasterweg waagerecht vom linken Rand bis zur rechten Mauer. Dort ist ein großes, geschlossenes graues Stahltor mit einer Lampe darüber.
Oberhalb des Mittelwegs stehen drei Gebäude nebeneinander, unterhalb drei Gebäude nebeneinander. Jedes Gebäude hat genau eine gut sichtbare Tür, die zum Mittelweg zeigt, und einen kurzen Pflasterweg von der Tür zum Mittelweg.
Oben links: Aufnahmegebäude, flacher heller Verwaltungsbau mit Glastür, davor ein Zeitungskasten.
Oben Mitte: Zellentrakt, langer dreistöckiger Bau mit vielen kleinen vergitterten Fenstern in Reihen.
Oben rechts: Sicherheitszentrale, grauer Betonbau mit Kameras auf dem Dach, rotem Warnlicht und gelb-schwarzen Warnstreifen.
Unten links: Werkstatt, Halle mit Sägezahndach, großem Holztor und einem Holzstapel davor.
Unten Mitte: Gericht, kleines Justizgebäude aus hellem Sandstein mit Säulen und Treppe.
Unten rechts: Kapelle, kleine Kirche mit Glockentürmchen, buntem Rundfenster und schlichtem Holzkreuz auf dem Dach.
Zwischen den Gebäuden Rasen, einige Bäume, Bänke und ein Basketballkorb. Keine Menschen, keine Fahrzeuge.
```

## 3 · Räume (gleicher Grundaufbau, jeweils ein Prompt)

Jeden der sieben Räume einzeln erzeugen: Grundaufbau kopieren und die Zeile „Raum:“ austauschen.

```
Isometrische Innenansicht eines Raums von schräg oben, Querformat 16:9. Sichtbar sind die hintere linke und die hintere rechte Wand, der Boden füllt die untere Bildhälfte. Gleiche Anordnung wie in allen Räumen: an der linken Wand eine große Pinnwand auf Holzbeinen mit bunten Zetteln; in der Raummitte ein großer Tisch mit Papieren und einer Bank davor; an der rechten Wand eine Tür; vorne links und vorne rechts viel freie Bodenfläche. Keine Menschen.
Raum: …
```

**raum-aufnahme.png**
```
Raum: Aufnahme eines Gefängnisses. Theke mit Glasscheibe, Wartebank, graue Schließfächer. Vorne links ein Zeitungsständer mit Zeitungen. Heller Linoleumboden, hellgraue Wände.
```

**raum-zellentrakt.png**
```
Raum: Gemeinschaftsraum im Zellentrakt. Vergittertes Fenster, Etagenbett, Bücherregal. Vorne rechts auf einem weißen Steinsockel eine goldene Waage mit zwei Schalen. Grauer Steinboden, cremefarbene Wände.
```

**raum-sicherheit.png**
```
Raum: Sicherheitszentrale. Wand mit vielen Bildschirmen, rotes Warnlicht an der Decke, gelb-schwarze Warnstreifen am Boden. Vorne links ein Pfosten mit einem gelben Warndreieck-Schild, darauf nur ein Ausrufezeichen. Grauer Boden, kühles Licht.
```

**raum-werkstatt.png**
```
Raum: Schreinerei im Gefängnis. Werkzeugwand mit Hammer, Säge und Zangen, Sägespäne am Boden, ein kleiner Holzofen. Vorne rechts eine Hobelbank mit Schraubstock. Holzboden, warmes Licht.
```

**raum-gericht.png**
```
Raum: kleiner Gerichtssaal. Erhöhter Richtertisch aus dunklem Holz an der hinteren Wand, Zeugenstand, Holzbänke. Vorne links ein Rednerpult. Dunkle Holzvertäfelung. Keine Wappen, keine Adler, keine Flaggen.
```

**raum-kapelle.png**
```
Raum: Kapelle im Gefängnis. Holzbänke, Altar mit zwei Kerzen, großes buntes Bleiglasfenster an der hinteren Wand, schlichtes lateinisches Holzkreuz. Vorne rechts ein Kerzenständer mit vier Kerzen. Steinboden, warmes Kerzenlicht.
```

**raum-tor.png**
```
Raum: Schleuse am Gefängnistor. Die Tür an der rechten Wand ist eine schwere Stahltür, daneben ein Schloss mit sechs Buchstabenrädern ohne Buchstaben. Spinde, Bank, Tageslicht durch ein vergittertes Fenster. Grauer Boden.
```

## 4 · Lernbilder (für die Rätsel am Tisch)

**lernbild-gericht.png**
```
Illustration im Comic-Stil, Querformat 16:10, keine Schrift. Links eine wütende Menschenmenge mit erhobenen Fäusten und einem leeren Protestschild. Keine Fackeln, keine Waffen, keine Seile. In der Mitte ein helles Gerichtsgebäude mit Säulen und Treppe. Rechts sitzt eine Bankangestellte allein auf einer Bank, die Hände vor dem Gesicht, erschöpft. Oben freier Himmel. Die drei Bereiche sind deutlich getrennt.
```

**lernbild-kapelle.png**
```
Vier bunte Bleiglasfenster nebeneinander an einer dunklen Steinwand, gleich groß, oben rund, mit Abstand dazwischen. Querformat 16:10, keine Schrift. Fenster 1: zwei gleiche Augen übereinander, dazwischen ein Gleichheitszeichen. Fenster 2: eine offene, erhobene Hand. Fenster 3: ein Baum, in dessen Krone ein kleiner Mann sitzt, darunter vier Goldmünzen. Fenster 4: Steine am Boden und eine Hand, die mit dem Finger in den Sand schreibt.
```

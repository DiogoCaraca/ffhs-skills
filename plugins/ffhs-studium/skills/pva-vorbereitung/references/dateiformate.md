# Dateiformate

Verbindlicher Aufbau je Dateityp. Diese Formate sind das Ergebnis einer Aufräumaktion, bei
der ein Vault von 3400 auf 2100 Zeilen geschrumpft wurde, weil er unbenutzbar geworden war.
Die weggelassenen Rubriken fehlen mit Absicht.

## Grundsatz

> Beim Öffnen einer Datei muss in zwei Sekunden klar sein, wo was steht.

Das erreicht man durch **immer gleiche Abschnitte in immer gleicher Reihenfolge**, nicht
durch gute Überschriften. Wenn jede Konzeptnotiz denselben Aufbau hat, muss man sie nicht
lesen, um sich zurechtzufinden.

## Bestehender Vault

Die Formate gelten für neue Vaults und für alles, was ein Vault offen lässt. Hat ein Vault
schon eine eigene Schreibweise für Tags, Überschriften, Tabellenspalten oder Zeitangaben,
folgen neue Dateien dem Vault: Einheitlichkeit im Vault zählt mehr als Übereinstimmung mit
diesem Dokument. Bestehende Tabellen (Kapitellandkarte, Vergleichstabellen) werden
ergänzt, nicht umgebaut. Eine Spalte oder ein Abschnitt, den dieses Dokument vorsieht und
der noch fehlt, darf angefügt werden. Was am Format abweicht und stört, gehört in den
Bericht, nicht in einen stillen Umbau. Ein sachlicher Fehler in einer bestehenden Datei
(eine falsche Kapitelangabe) wird berichtigt und im Bericht genannt.

Vier Dinge übernimmt eine neue Datei nicht, auch wenn ältere Dateien des Vaults sie haben:
Zeilen unter den Lernzielen, Lernziele einzelner Aufträge in der LE-Übersicht, einen
Abschnitt `## Lektüre` in der Vorbereitungsnotiz und einen Phasenordner, in dem nur die
Notiz liegt. Die älteren Dateien bleiben, wie und wo sie sind, und werden an diesen
Stellen nicht ergänzt.

---

## Konzeptnotiz

Der wichtigste Dateityp, und der einzige, in dem erklärt wird. Aufbau, Schreibregeln und
Muster stehen beim Skill, der sie schreibt: `leseauftrag/references/konzeptnotiz.md`.

Kurzfassung des Aufbaus, damit die Hüllen stimmen: Kopf direkt unter der H1 (was es ist,
wozu es dient), dann `## Theorie`, `## Beispiel`, `## Quelle`. `## Offen` nur, wenn die
Person selbst etwas klären muss, vor `## Quelle`.

Braucht ein Begriff eine Abgrenzung zu Nachbarbegriffen, gehört die als **eine Tabelle in
die LE-Übersicht**, wo alle verwandten Begriffe nebeneinanderstehen - nicht in jede
einzelne Notiz.

---

## LE-Übersicht

Der Einstieg in eine Lerneinheit. Beantwortet: Was muss ich können, worum geht es und wie
hängt es zusammen, welche Notizen lese ich in welcher Reihenfolge, wo steht es im Buch.

```markdown
---
LE: 1
thema: Vektorgeometrie in der Ebene und im Raum
tags: [linalg/le1]
---

# LE1 - Vektorgeometrie in der Ebene und im Raum

Vorbereitung: [[PVA1 - Vorbereitung]]

## Lernziele

- [ ] Geradengleichungen in Parameterform, in der Ebene und im Raum
- [ ] Schnittpunkte zweier Geraden, Durchstosspunkt einer Geraden durch eine Ebene

## Überblick

Die Lerneinheit beschreibt Geometrie mit Zahlen. Ein [[Vektor]] ist ein Pfeil mit Richtung und Länge, seine Länge misst die [[Norm eines Vektors]]. Zwei Produkte machen aus zwei Vektoren eine Aussage über ihre Lage zueinander: Das [[Skalarprodukt]] liefert eine Zahl und damit den Winkel, das [[Kreuzprodukt]] liefert einen Vektor, der auf beiden senkrecht steht.

Mit diesen Werkzeugen lassen sich Geraden und Ebenen als Gleichungen schreiben ([[Parameterform einer Geraden]], [[Parameterform einer Ebene]]). Daraus folgen die Aufgaben der Lernziele: Schnittpunkte berechnen und [[Abstandsprobleme]] lösen.

Vorausgesetzt: Sinus und Kosinus am rechtwinkligen Dreieck (Schulstoff, nicht im Socher).

## Konzepte

**Grundlagen**
[[Vektor]] · [[Norm eines Vektors]]

**Noch ohne Notiz**
[[Lagebeziehungen]]

**Die vier Produkte**

| | Eingabe | Ergebnis | Wo | Misst |
|---|---|---|---|---|
| [[Skalarprodukt]] | 2 Vektoren | Zahl | jedes $\mathbb{R}^n$ | Winkel, Projektion |
| [[Kreuzprodukt]] | 2 Vektoren | **Vektor** | nur $\mathbb{R}^3$ | Fläche, Normalenrichtung |

## Merksatz

$$\cos\varphi = \frac{v \cdot w}{\|v\|\,\|w\|} \qquad \sin\varphi = \frac{\det(v,w)}{\|v\|\,\|w\|}$$

> **Kosinus liefert den Wert des Winkels, Sinus die Orientierung.**

## Lehrmittel

**Socher ist hier das primäre Buch.** Der Auftrag nennt Kapitel 8 und 9, im Buch sind es **9 und 10**.

| Thema | Socher | Seite |
|---|---|---|
| Vektoren in der Ebene | 9.2 | 194 |
| Winkel, Skalarprodukt, Determinante | 9.3 | 202 |

### Lücken im Lehrmittel

- Schnittgerade zweier Ebenen: im Socher nur als Aufgabe 10.3/3, kein Verfahren im Text. Suchrichtung: Teschl Bd. 1, Kap. 9.
- Abstand zweier Geraden im Raum: 0 Treffer im Socher.
```

| Abschnitt | Inhalt |
|---|---|
| `## Lernziele` | die Lernziele der PVA, wörtlich aus dem Überblick des Vorbereitungsauftrags, als Checkliste. Lernziele, die nur ein einzelner Auftrag nennt (Leseauftrag, Aufgabe, Selbsttest), stehen nicht hier, sondern in der Vorbereitungsnotiz bei ihrem Auftrag. Jedes Lernziel ist eine Zeile, darunter steht nichts: keine Notiz-Links, kein „Noch offen". Welche Notizen es gibt, zeigen `## Überblick` und `## Konzepte`, was fehlt, steht unter „Noch ohne Notiz" und „Lücken im Lehrmittel". |
| `## Überblick` | Der rote Faden in ein bis zwei Absätzen Klartext, für jemanden, der den Stoff noch nicht kennt: worum es geht, welches Problem die Lerneinheit löst, wie die Konzepte aufeinander aufbauen. Jede Konzeptnotiz ist an der Stelle verlinkt, an der sie im Gedankengang vorkommt. Das ergibt die Lesereihenfolge. Greift der Gedankengang auf eine spätere Notiz vor, steht sie als eigene Zeile „Lesereihenfolge" darunter. Dann die Zeile „Vorausgesetzt": was das Kapitel aus früheren Kapiteln als bekannt annimmt, in wenigen Sätzen mit Fundstelle. |
| `## Konzepte` | die Notizen gruppiert, dazu die Tabellen, die mehrere Begriffe nebeneinanderstellen: Vergleiche (drei Verfahren nach denselben Kriterien) und Zuordnungen (welche Lage verlangt welches Verfahren). Unter „Noch ohne Notiz" die Begriffe, die ein Lernziel verlangt und die noch keine Notiz haben. |
| `## Merksatz` | optional, nur wenn das Kapitel wirklich eine tragende Idee hat: eine Aussage des Buchs aus dem Kern-Stoff, mit Seite, ohne eigene Übertragung. Höchstens einer pro Lerneinheit, sonst ist es keiner. |
| `## Lehrmittel` | Fundstellen mit Kapitel und Seite, darüber der Kapitelversatz, falls Auftrag und Buch abweichen. Von hier und von den Quellenzeilen der Konzeptnotizen aus geht die Person ins Lehrmittel, eine Lesetabelle in der Vorbereitungsnotiz gibt es nicht. Stoff, den ein Lernziel braucht und der ausserhalb der genannten Kapitel steht, als Zeile mit dem Vermerk *(ausserhalb Auftrag)*. Darunter `### Lücken im Lehrmittel`, wenn es welche gibt: je Lernziel ohne Fundstelle ein Satz mit Suchrichtung. Trefferzahlen und Suchbelege stehen in der Kapitellandkarte. |

Der Überblick erklärt nichts im Detail, das tun die Konzeptnotizen. Er sagt, wie die Teile
zusammengehören, damit man weiss, womit man anfängt und warum das Nächste folgt. Ein
Absatz ist eine Zeile.

Umfang rund 40 bis 100 Zeilen. Für noch nicht bearbeitete Lerneinheiten reichen Lernziele
aus dem Modulplan, Konzeptliste und Lehrmitteltabelle, der Überblick entsteht mit dem
ersten Leseauftrag und deckt ab, was gelesen wurde.

---

## PVA-Dateien

**Drei** Notizen pro Präsenzveranstaltung, eine je Phase. Sie liegen direkt im Ordner der
PVA. Sie sind so lang, wie die Aufträge und ihre Bearbeitung es verlangen, und enthalten
sonst nichts.

```
03_PVA/PVA1/
├── PVA1 - Vorbereitung.md
├── PVA1 - Praesenznotizen.md
└── PVA1 - Nachbereitung.md
```

**Ein Phasenordner entsteht erst, wenn eine Phase mehr braucht als ihre Notiz:** ein
Dokument (Folien, PDF, Word), ein Bild, eine zweite Notiz. Dann zieht die Notiz mit den
weiteren Dateien in den Ordner ihrer Phase. Die anderen Phasen bleiben, wie sie sind:

```
03_PVA/PVA3/
├── 01_Vorbereitung/
│   ├── PVA3 - Vorbereitung.md
│   └── Betriebssystemhaertung_4.pdf
├── PVA3 - Praesenznotizen.md
└── PVA3 - Nachbereitung.md
```

Die Phasenordner heissen `01_Vorbereitung`, `02_PVA` und `03_Nachbereitung`. Die Notiz
behält beim Umzug ihren Namen, Wikilinks auf sie gelten weiter, weil Obsidian über den
Dateinamen auflöst und nicht über den Pfad. Liegt im PVA-Ordner eine lose Datei, die eine
der drei Notizen einbindet oder verlinkt (ein eingefügtes Bild, ein abgelegtes PDF), zieht
sie mit dieser Notiz in den Phasenordner. Ein Phasenordner, in dem nur die Notiz liegt,
wird nicht angelegt: Er ist ein Klick ohne Inhalt.

**Keine `PVAx - Uebersicht.md`.** Ein Hub, der nur Termin und drei Links auf die
Phasennotizen trägt, ist ebenfalls ein Klick ohne Inhalt - der Ordner einer PVA ist
selbsterklärend. Termin und Fragen stehen in den Präsenznotizen, die Lerneinheit im
Frontmatter.

**Die PVA-Ordner sind Arbeitsablagen.** Sie tragen, was **abzuarbeiten** ist: die Aufträge,
deren eigene Lernziele und ihre Bearbeitung. Die Lernziele der PVA, die Theorie, die
Fundstellen im Lehrmittel und dessen Lücken stehen in der LE-Übersicht und den
Konzeptnotizen - dort sucht man sie im Semester und vor der Prüfung.

### PVAx - Vorbereitung

Hier werden Aufträge bearbeitet, nichts sonst. Die Theorie liest die Person in der
LE-Übersicht und den Konzeptnotizen, und von dort geht sie ins Lehrmittel.

```markdown
---
pva: 3
phase: Vorbereitung
LE: 3
tags: [<modulcode>/pva, <modulcode>/pva3]
---

# PVA3 - Vorbereitung

Lernziele und Theorie: [[LE3 - Uebersicht]]

## Aufträge

- [x] Video Firewall Grundlagen
- [ ] Leseauftrag Eckert
- [ ] Selbsttest Netzwerksicherheit
- [ ] Präsentation Betriebssystemhärtung
  - [ ] Massnahmen für Server, Client und Cloud sammeln
  - [ ] Höchstens fünf Folien erstellen
  - [ ] Als PDF abgeben
- [ ] KI-Aufgabe Hardening und Log-Analyse

## Leseauftrag Eckert

**Lernziele**

- [ ] Ich kann den Nutzen von IPsec grob beschreiben.

## Präsentation Betriebssystemhärtung

**Lernziele**

- [ ] Ich kann grundlegende Hardening-Massnahmen für Server, Client und Cloud erläutern.
- [ ] Ich kann die Bedeutung der Reduktion der Angriffsfläche für die Systemsicherheit begründen.

Folien: [[Betriebssystemhaertung_4.pdf]]

## KI-Aufgabe Hardening und Log-Analyse

**Lernziele**

- [ ] Ich kann KI-Werkzeuge für eine Hardening-Checkliste und eine einfache Log-Zusammenfassung nutzen.

### Hardening-Checkliste



### Log-Zusammenfassung


```

| Abschnitt | Inhalt |
|---|---|
| Kopfzeile | ein Link auf die LE-Übersicht - dort stehen die Lernziele der PVA und die Theorie |
| `## Aufträge` | je Auftrag eine Zeile mit seinem Namen, Erledigtes abgehakt. Nennt ein Auftrag mehrere Schritte, stehen sie eingerückt darunter, je eine kurze Zeile. Sonst nichts: keine Wikilinks, keine Sprungmarken, keine Stoffhinweise, keine Aufwands- und Zeitangaben, keine Anmerkungen. |
| `## <Auftrag>` | ein Abschnitt je Auftrag, in der Reihenfolge der Checkliste, mit dem Namen aus der Checkliste als Überschrift. Zuerst unter `**Lernziele**` die Lernziele, die der Auftrag selbst nennt, wörtlich als Checkliste, je eine Zeile und nichts darunter. Dann die Bearbeitung. |

Was unter den Lernzielen steht, hängt von der Art des Auftrags ab:

| Der Auftrag verlangt | Bearbeitung |
|---|---|
| Geschriebenes in der Notiz (Bulletpoints, Begriffsliste, Konzept, Text) | Platz dafür, leer gelassen. Verlangt der Auftrag mehrere Ergebnisse, je eine leere `###`-Überschrift. |
| ein eigenes Dokument (Folien, PDF, Word) | ein Link auf das Dokument. Es liegt mit der Vorbereitungsnotiz im Phasenordner `01_Vorbereitung`, der dafür entsteht. Der Link steht, sobald die Datei dort liegt oder der Auftrag den Dateinamen vorgibt. |
| nichts Geschriebenes (Lektüre, Video, Selbsttest, Forum) | nichts, oder eine Anmerkung in einer Zeile, etwa eine Abgabefrist |

Ein Auftrag ohne eigene Lernziele und ohne Bearbeitung bekommt keinen Abschnitt, die Zeile
in der Checkliste genügt (im Beispiel das Video und der Selbsttest).

**Nicht enthalten:**

- die Lernziele der PVA: Sie stehen in der LE-Übersicht.
- ein Abschnitt zur Lektüre: keine Kapiteltabelle, keine Seiten, keine Gewichte, kein
  Kapitelversatz. Fundstellen und Versatz stehen in der LE-Übersicht unter `## Lehrmittel`
  und in der Kapitellandkarte, die Gewichtung ebenfalls in der Kapitellandkarte.
- Hinweise, in welcher Notiz oder welchem Kapitel der Stoff zu einem Auftrag steht.
- Lehrmittel-Lücken, Aufwandsangaben, Hinweise auf Kurztests oder Notengewichte,
  organisatorische Fragenlisten.

### PVAx - Praesenznotizen

Fast leer - hier wird während der Präsenz getippt. `datum:` im Frontmatter trägt den Termin.

```markdown
---
pva: 1
phase: PVA
LE: 1
datum: 
tags: [<modulcode>/pva, <modulcode>/pva1]
---

# PVA1 - Präsenznotizen

## Fragen für die Präsenz

- [ ] 

## Mitschrift



## Beispiele von der Tafel



## Für die Nachbereitung

- [ ] 
```

*Fragen für die Präsenz* steht zuoberst, weil man sie vor dem Termin sammelt und zu Beginn
braucht. Der Skill `leseauftrag` trägt dort die Lücken ein, die weder Buch noch Auftrag
schliessen (etwa „Gegenmassnahme gegen Portscans: steht nicht im Lehrmittel"). Die
Leerzeilen unter den Überschriften sind Absicht: Der Cursor landet direkt an der richtigen
Stelle.

### PVAx - Nachbereitung

Zwei Abschnitte: `## Aufträge` mit leerer Checkbox, `## Bearbeitung` leer. Nennt der Auftrag
nach der Präsenz konkrete Schritte (Abgabe, Aufgabenserie), kommen die als Checkliste hinein.

---

## Python-Cheatsheet

Eine Datei für das ganze Modul, nach Lerneinheit gegliedert. Echter, lauffähiger Code -
keine Funktionsnamen-Tabelle, keine Platzhalter.

```markdown
## LE1 - Vektorgeometrie

```python
v @ w                             # Skalarprodukt
np.linalg.det(np.array([v, w]))   # Determinante 2x2
np.cross(v, w)                    # Kreuzprodukt (nur 3D)
```

**Winkel** - `np.clip` ist Pflicht, sonst bricht `arccos` bei Rundung ab:

```python
cos = v @ w / (np.linalg.norm(v) * np.linalg.norm(w))
phi = np.degrees(np.arccos(np.clip(cos, -1, 1)))
```
```

Fallen als Kommentar hinter der Zeile oder als kurzer Fettsatz über dem Block. Am Ende ein
Abschnitt `## Die drei Fallen` mit den teuersten Fehlern des Moduls.

---

## Kapitellandkarte

Pro Lehrmittel eine Datei in `07_Quellen`. Enthält:

1. Bibliografische Zeile
2. **Kapitelversatz** als Callout, nur falls Auftrag und Buch abweichen
3. **Abdeckung**: welche Lerneinheiten das Buch behandelt und welche nicht, mit der
   Suchmethode belegt (0 Treffer für Begriff X). „Nicht im Buch" und „im Buch, aber
   ausserhalb der Leseaufträge" sind zwei verschiedene Befunde.
4. Tabelle LE / Thema / Kapitel / Seite
5. **Nicht im Buch**: Liste der Lernziele ohne Fundstelle
6. Eigenheiten (Programmiersprache des Buchs, wo die Lösungen liegen, Druckfehler und im PDF
   verstümmelte Stellen mit Seite)
7. **Gewichtung**: je gelesenem Kapitel eine Tabelle Block / Seiten / Gewicht, am Ende der
   Datei

Nur eintragen, was tatsächlich im Inhalts- oder Sachwortverzeichnis gefunden wurde.

Die Gewichtung ist das Gedächtnis des Skills `leseauftrag`, nicht Lesestoff für die Person.
Wer dasselbe Kapitel später wieder braucht (eine Notiz neu schreiben, ein weiteres
Lernziel), findet die Seiten, ohne das Kapitel noch einmal ganz zu lesen.

```markdown
## Gewichtung

### Kapitel 9

Gewichtet für: PVA1

| Block | Seiten | Gewicht |
|---|---|---|
| 9.1 Einführung | 193 | überspringen |
| 9.2 Vektoren | 194-201 | Kern |
| 9.3 Winkel, Skalarprodukt und Determinante | 202-205 | Kern |
| 9.3 darin: Herleitung der Additionstheoreme | 204 | überspringen |
```

Die Blöcke sind so fein geschnitten, wie das Gewicht wechselt, ein abweichender Teil
bekommt eine eigene Zeile „darin: ...". Die Zeile „Gewichtet für" nennt die PVA oder die
Aufträge, gegen deren Lernziele gewichtet wurde. Wird ein Kapitel für weitere Lernziele
neu gewichtet, bleibt es bei einer Tabelle: Ein Block trägt das höchste Gewicht, das er
bisher bekommen hat, und „Gewichtet für" wird ergänzt. „überspringen" heisst also: Kein
Lernziel hat den Block bisher gebraucht.

---

## Frontmatter

Knapp halten. Was nicht gefiltert oder sortiert wird, gehört nicht hinein.

```yaml
---
LE: 1
tags: [linalg/konzept, linalg/le1]
---
```

Bei PVA-Dateien zusätzlich `pva:` und `phase:` (`Vorbereitung` / `PVA` / `Nachbereitung`).

**Weglassen:** `status:`, `kompetenzziel:`, `typ:`, `quelle:` - das erzeugt Pflegeaufwand
ohne Nutzen. Fortschritt wird über die Checkboxen der Lernziele sichtbar.

---

## Dateinamen

Reines ASCII: `A-Z a-z 0-9 Leerzeichen - _ .`

| Verboten | Ersetzen durch |
|---|---|
| `ä ö ü` | `ae oe ue` |
| `ß` | `ss` |
| `–` `—` | `-` |
| Emoji, `→`, `…` | ausschreiben |

**Im Dateiinhalt gilt das nicht** - Überschriften und Text tragen korrektes Deutsch. Die
Datei heisst `LE1 - Uebersicht.md`, die H1 darin lautet `# LE1 - Übersicht`.

Jeder Dateiname im Vault muss **eindeutig** sein, weil Obsidian Wikilinks über den
Dateinamen auflöst, nicht über den Pfad. Deshalb `_Ueber 02_Konzepte.md` statt
`_Ueber diesen Ordner.md`.

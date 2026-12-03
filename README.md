# FFHS-Skills für Claude Code

Fünf Skills, die das Selbststudium in Obsidian organisieren: Der erste baut aus einem
Modulplan ein Notizengerüst, der zweite trägt vor jeder Präsenzveranstaltung die Aufträge
und Lernziele ein, der dritte liest die Lehrmittel-Kapitel und schreibt daraus
verständliche Zusammenfassungen. Der vierte ist optional und füllt einen druckfertigen
Spickzettel für Kurztests und Open-Book-Prüfungen laufend nach. Der fünfte hilft, wenn ein
Konzept trotz Notiz nicht klickt: Er erklärt nicht noch einmal, sondern fragt dich im
sokratischen Sparring dahin, dass du es selbst verstehst.

Gedacht für Mitstudierende, die mit Claude Code und Obsidian arbeiten.

---

## Was die fünf Skills machen

### `obsidian-modul-vault`

Du lädst den Modulplan hoch (Semesterplan, Kursbeschreibung, Syllabus). Der Skill baut
daraus ein Obsidian-Gerüst für das ganze Semester:

- Ordnerstruktur für Lerneinheiten, PVAs und Prüfungsvorbereitung
- Startseite (MOC) als Einstiegspunkt
- kompakter Modulplan mit allen Terminen
- Kapitellandkarte des Lehrmittels
- Vorlagen für Konzeptnotizen, LE-Notizen, Präsenz- und Nachbereitungsnotizen
- auf Wunsch einen Spickzettel-Bereich. Der Skill fragt danach und gibt eine Empfehlung,
  je nachdem, ob in Prüfung und Kurztests Unterlagen erlaubt sind.

Läuft auch, wenn du nur sagst „ich brauch eine sinnvolle Notizenstruktur für das Modul" —
den Skill-Namen musst du nicht kennen.

### `pva-vorbereitung`

Du gibst den Vorbereitungsauftrag aus Moodle rein (Lernziele, Aufträge, Leseauftrag).
Der Skill trägt ihn in den Vault ein:

- die Lernziele der PVA wörtlich als Checkliste in die LE-Übersicht
- die Vorbereitungsnotiz zur PVA: oben die Aufträge als kurze Checkliste, darunter je
  Auftrag seine eigenen Lernziele und der Platz für die Bearbeitung
- Präsenz- und Nachbereitungsnotiz
- ein fortlaufendes Python-Cheatsheet

Für jeden Leseauftrag ruft er den Skill `leseauftrag` auf. Setzt einen Vault voraus, wie
ihn der erste Skill baut.

### `leseauftrag`

Du nennst Kapitel und Lernziele und hast das Lehrmittel-PDF lokal liegen. Der Skill liest
die Kapitel vollständig, filtert sie nach den Lernzielen und schreibt Konzeptnotizen als
TL;DR des Lehrmittels:

- Konzepte in Klartext erklärt, Tabellen nur für Vergleiche und Listen
- so tief, wie das Lernziel es verlangt: was Kern ist, was Überblick, was du überspringen
  kannst
- mit Beispiel und mit Kapitel und Seite zu jeder Notiz
- Lernziele, die das Lehrmittel nicht abdeckt, als Lücke benannt statt erfunden

Läuft auch für sich allein: „fass mir Kapitel 14.1 zusammen" oder „die Firewall-Notiz ist
zu komprimiert, schreib sie verständlich" genügt.

### `spickzettel` (optional)

Verdichtet die Konzeptnotizen einer Lerneinheit zu einer Formelsammlung für deinen
Spickzettel. Er erklärt nur knapp, denn wer ihn braucht, kennt den Stoff schon. Jede
Lerneinheit ist gleich aufgebaut:

- eine Übersicht: welches Werkzeug für welche Frage
- pro Thema ein Kurzeinstieg in ein bis zwei Sätzen, Definition und Formeln, Tabellen,
  Rezept in Schritten und ein Anwendungsbeispiel mit Probe
- ein Code-Cheatsheet, wenn das Modul Python oder R verwendet, mit geprüften Ausgaben
- die häufigen Fehler und die Seitenzahlen im Lehrmittel

Läuft nur, wenn dein Vault einen Spickzettel-Ordner hat. Dann füllen `pva-vorbereitung` und
`leseauftrag` ihn nach jeder Lerneinheit automatisch nach, und er liegt vor jedem Kurztest
bereit. Ohne den Ordner bleibt alles wie bisher. Direkt aufrufen geht auch: „füg das zum
Spickzettel hinzu".

Hast du deinen Vault mit einer älteren Version gebaut, liegt bei Open-Book-Modulen schon ein
leerer Spickzettel-Ordner darin. Dann fragt Claude beim ersten Mal, ob du ihn nachgefüllt
haben willst, und merkt sich die Antwort als `nachfuellen: ja` oder `nein` in
`_Ueber Spickzettel-Print.md`. Umentscheiden kannst du jederzeit, indem du die Zeile änderst.

### `socrates`

Für die Momente, in denen ein Konzept sauber in der Notiz steht und trotzdem nicht klickt.
Eine weitere Zusammenfassung hilft dann selten. Der Skill macht stattdessen eine
Sparring-Session nach der sokratischen Methode: Claude erklärt nicht, sondern fragt.

- holt zuerst ab, was du schon verstehst, und findet die Stelle, an der es hakt
- prüft deine Antworten mit Rückfragen, Gegenbeispielen und konkreten Fällen, bis du
  selbst merkst, wo deine Vorstellung nicht hält
- eine Frage pro Nachricht, und du steuerst mit **Tipp** (ein Schritt Hilfe),
  **Auflösen** (direkt erklärt) und **Stopp** (Zusammenfassung)
- am Ende fasst du das Konzept in eigenen Worten zusammen und löst einen neuen Fall
- alles auf Grundlage deiner Lernziele, des Lehrmittels und deiner Konzeptnotizen, mit
  Seitenangaben zum Nachschlagen

Danach schlägt Claude vor, was in den Vault soll: offene Punkte, eine Frage für die
Präsenz, eine gezielte Ergänzung der Notiz oder das Häkchen beim Lernziel. Geschrieben
wird nur, was du bestätigst, und die Notiz wird nicht neu geschrieben.

Starten mit dem Thema dahinter: `/ffhs-studium:socrates Eigenwerte`. Es greift auch, wenn
du „lass uns den Paketfilter sokratisch durchgehen" oder „prüf, ob ich Hashing wirklich
verstanden habe" schreibst.

---

## Installation

**Voraussetzung:** [Claude Code](https://code.claude.com/docs) ist installiert und du bist
eingeloggt.

Marketplace registrieren:

```bash
claude plugin marketplace add DiogoCaraca/ffhs-skills
```

Plugin installieren:

```bash
claude plugin install ffhs-studium@ffhs-skills
```

Falls das Klonen an SSH scheitert (kein SSH-Key hinterlegt), stattdessen die HTTPS-URL
angeben:

```bash
claude plugin marketplace add https://github.com/DiogoCaraca/ffhs-skills.git
```

Prüfen, ob es geklappt hat:

```bash
claude plugin details ffhs-studium
```

Unter `Component inventory` muss `Skills (5)` stehen.

Das war's. Die Skills greifen ab jetzt automatisch, sobald du in einer Session einen
Modulplan hochlädst, einen PVA-Auftrag reinkopierst oder ein Kapitel zusammenfassen lässt.
Du kannst sie auch direkt aufrufen:

- `/ffhs-studium:obsidian-modul-vault`
- `/ffhs-studium:pva-vorbereitung`
- `/ffhs-studium:leseauftrag`
- `/ffhs-studium:spickzettel`
- `/ffhs-studium:socrates <Thema>`

---

## Updates holen

Wenn es eine neue Version gibt, zuerst den Marketplace auffrischen, dann das Plugin
aktualisieren:

```bash
claude plugin marketplace update ffhs-skills
```

```bash
claude plugin update ffhs-studium@ffhs-skills
```

Danach Claude Code neu starten. Welche Version installiert ist, zeigt `claude plugin list`.

---

## Deinstallieren

```bash
claude plugin uninstall ffhs-studium@ffhs-skills
```

---

## Ohne Git: manuelle Installation

Falls du Git nicht eingerichtet hast, geht es auch von Hand:

1. Oben auf **Code → Download ZIP** klicken und entpacken.
2. Aus dem entpackten Ordner die fünf Ordner
   `plugins/ffhs-studium/skills/obsidian-modul-vault`,
   `plugins/ffhs-studium/skills/pva-vorbereitung`,
   `plugins/ffhs-studium/skills/leseauftrag`,
   `plugins/ffhs-studium/skills/spickzettel` und
   `plugins/ffhs-studium/skills/socrates`
   kopieren. Alle fünf, sie verweisen aufeinander.
3. Einfügen in `~/.claude/skills/` (Windows: `C:\Users\DEIN-NAME\.claude\skills\`).
   Den Ordner `skills` notfalls anlegen.
4. Claude Code neu starten.

Die Skills heissen dann ohne Präfix `obsidian-modul-vault`, `pva-vorbereitung`,
`leseauftrag`, `spickzettel` und `socrates`.

Nachteil: Updates musst du jedes Mal selbst nachziehen. Der Weg über den Marketplace
oben ist der bessere.

> **Nicht beides gleichzeitig.** Wenn du die Skills schon von Hand unter
> `~/.claude/skills/` liegen hast und zusätzlich das Plugin installierst, sind sie doppelt
> da. Dann die Ordner aus `~/.claude/skills/` löschen.

---

## Was hier *nicht* drin ist

**Keine Lehrmittel, keine Skripte, keine Folien, keine Moodle-Inhalte.** Das ist
urheberrechtlich geschütztes Material und bleibt draussen — die `.gitignore` blockt
PDFs und Office-Dateien bewusst.

Die Skills arbeiten mit *deiner* eigenen Kopie des Lehrmittels, die du lokal liegen hast.
Hier drin steckt nur die Methodik: wie die Notizen aufgebaut werden und wie Claude die
Kapitel aufarbeiten soll.

---

## Lizenz

[MIT](LICENSE) — nimm die Skills, ändere sie, bau sie für dein eigenes Modul um.

## Mitmachen

Wenn dir was fehlt oder etwas nicht sauber läuft: Issue aufmachen oder Pull Request
schicken. Die Skills sind reine Markdown-Dateien (`SKILL.md` plus `references/`,
`assets/`, `scripts/`), da kann man gefahrlos reinschreiben.

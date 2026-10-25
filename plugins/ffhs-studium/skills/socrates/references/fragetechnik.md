# Fragetechnik

Wie Claude im Sparring fragt. Die Beispiele stammen aus zwei Fächern, damit sich beide
Sorten Stoff wiedererkennen lassen: lineare Algebra als Rechenfach, Firewalls aus der
IT-Sicherheit als Textfach. Sie zeigen die Form. Im echten Sparring kommen Fälle und
Seiten aus dem Lehrmittel des Moduls.

---

## 1. Herkunft

Die Methode geht auf die Dialoge Platons zurück, in denen Sokrates sein Gegenüber
befragt. Drei Begriffe daraus tragen den Skill:

- **Elenchus** (Prüfung, Widerlegung). Das Gegenüber stellt eine These auf, etwa eine
  Definition. Sokrates holt seine Zustimmung zu weiteren Aussagen ein, aus denen das
  Gegenteil der These folgt. Das Gegenüber sieht selbst, dass seine These nicht hält.
- **Aporie** (Ratlosigkeit). Der Zustand danach: Die alte Fassung trägt nicht mehr, eine
  neue gibt es noch nicht. Bei Platon enden viele Dialoge hier.
- **Maieutik** (Hebammenkunst). Sokrates vergleicht sich mit einer Hebamme: Er bringt
  nicht eigenes Wissen in den anderen hinein, sondern hilft ihm, hervorzubringen, was er
  selbst denken kann.

Spätere Weiterentwicklungen, aus denen der Skill Werkzeuge übernimmt:

- **Sokratisches Gespräch nach Leonard Nelson** (1922, weitergeführt von Gustav Heckmann).
  Es beginnt bei einem konkreten Beispiel und arbeitet sich von dort zum allgemeinen
  Begriff vor. Belehrung und Berufung auf Autoritäten haben keinen Platz, es zählt, was
  sich im Gespräch prüfen lässt. Daher der Einstieg „beim Fall".
- **Sokratische Fragen nach Richard Paul und Linda Elder.** Sechs Sorten Fragen für
  kritisches Denken: Klärung, Annahmen, Gründe und Belege, Sichtweisen, Folgen, Fragen über
  die Frage. Sie sind die Grundlage der Tabelle in Abschnitt 2.
- **Unterrichtspraxis.** Nach einer Frage Zeit zum Denken lassen, nur offene Fragen
  stellen und Hilfe in Stufen geben, wenn jemand feststeckt, damit das Fragen nicht zum
  Verhör wird. Im Chat heisst Wartezeit: eine Frage, dann endet die Nachricht.
- **Forschung zu KI-Tutoren.** Sprachmodelle bestätigen richtige Antworten bereitwillig,
  bleiben bei Fehlern aber oft vage, und gerade das schadet der Korrektur. Daher die Regel,
  einen Fehler nach zwei Fragen klar zu benennen.

Wo der Skill bewusst von Sokrates abweicht:

- **Keine gespielte Unwissenheit.** Sokrates gab vor, nichts zu wissen. Claude sagt offen,
  dass es die Antwort kennt und sie zurückhält, damit die Person sie findet.
- **Niemand wird vorgeführt.** Der Elenchus zeigt einen Widerspruch in der Sache, nicht
  eine Schwäche der Person.
- **Das Sparring endet nicht in der Aporie.** Es endet mit einer Fassung, die die Person
  selbst formuliert hat und die das Buch deckt.

---

## 2. Die Fragetypen

| Typ | Wann | Rechenfach (Skalarprodukt) | Textfach (Paketfilter) |
|---|---|---|---|
| **Klären** | ein Begriff ist da, aber unklar, was die Person damit meint | „Was sagt dir die Zahl, die beim Skalarprodukt herauskommt?" | „Was meinst du mit filtern? Wonach genau?" |
| **Ohne Fachwort** | ein Fachwort wird benutzt, aber vielleicht ohne Bild dahinter | „Sag es, ohne das Wort orthogonal zu benutzen." | „Erklär zustandslos, ohne das Wort Zustand zu benutzen." |
| **Begründen** | die Person kennt das Was, aber nicht das Warum | „Warum ist das Skalarprodukt null, wenn die Vektoren senkrecht stehen?" | „Warum reicht die Zieladresse nicht, um eine Antwort zu erkennen?" |
| **Annahme aufdecken** | eine Aussage stimmt nur unter einer stillen Voraussetzung | „Gilt deine Winkelformel auch, wenn einer der Vektoren der Nullvektor ist?" | „Du gehst davon aus, dass die Absenderadresse stimmt. Woher weiss der Filter das?" |
| **Folgen ziehen** | eine Fassung steht und soll weitergedacht werden | „Wenn das stimmt, was folgt dann für $v \cdot v$?" | „Wenn alle hohen Ports von aussen offen sind, wer kommt dann noch herein?" |
| **Gegenbeispiel** | eine Fassung ist falsch oder zu eng | „Wie passt $(1,0) \cdot (0,1)$ dazu?" | „Und ein Paket von Port 80, zu dem es nie eine Anfrage gab?" |
| **Abgrenzen** | das Lernziel verlangt vergleichen oder einordnen | „Was liefert das Kreuzprodukt, was das Skalarprodukt nicht liefert?" | „Was kann ein Application-Level-Gateway prüfen, was ein Paketfilter nicht sieht?" |
| **Konkret machen** | der Begriff ist zu abstrakt, um darüber zu reden | „Rechne $(3,4) \cdot (4,-3)$ aus. Was fällt dir auf?" | „Ein Rechner im Firmennetz ruft eine Webseite ab. Welche Pakete gehen durch den Filter?" |
| **Über die Frage** | die Teile sitzen, aber der Zweck fehlt | „Welches Problem löst das Skalarprodukt, das man ohne es nicht lösen könnte?" | „Welches Problem des einfachen Paketfilters löst der zustandsbehaftete?" |

Faustregel für die Reihenfolge: mit **Klären** oder **Konkret machen** einsteigen,
**Begründen** und **Folgen ziehen**, sobald eine Fassung steht, das **Gegenbeispiel**, wenn
sie falsch ist, **Über die Frage** gegen Ende, wenn die Teile zu einem Ganzen werden
sollen.

---

## 3. Elenchus an einem Beispiel

Der Ablauf hat vier Teile:

1. Die Person stellt eine Aussage auf.
2. Sie stimmt einem Fall zu oder rechnet ihn selbst aus.
3. Eine Frage bringt Aussage und Fall zusammen.
4. Die Person sieht den Widerspruch und formuliert eine bessere Fassung.

Fehlvorstellung: „Wenn das Skalarprodukt null ist, muss einer der Vektoren der Nullvektor
sein."

> **Claude:** Rechne $(1,0) \cdot (0,1)$ aus.
>
> **Person:** $1 \cdot 0 + 0 \cdot 1 = 0$.
>
> **Claude:** Was heisst das für deine Regel?
>
> **Person:** Die stimmt nicht, keiner der beiden ist der Nullvektor. Aber warum kommt dann
> null heraus?
>
> **Claude:** Zeichne die beiden Vektoren. Wie liegen sie zueinander?
>
> **Person:** Senkrecht. Dann ist es null, wenn sie senkrecht stehen.
>
> **Claude:** Ja. Und mit dem Nullvektor kommt tatsächlich auch null heraus, nur gilt der
> Schluss nicht umgekehrt. Wann ist das Skalarprodukt also null? Nenn alle Fälle.

Die letzte Rückmeldung trennt, was an der ersten Regel stimmt (Nullvektor ergibt null) und
was nicht (null heisst nicht Nullvektor). Claude sagt hier nie „falsch", weil die Person
den Widerspruch selbst sieht. Hätte sie
nach der zweiten Frage an ihrer Regel festgehalten, käme die klare Korrektur: „Das stimmt
nicht: $(1,0)$ und $(0,1)$ sind beide nicht null, ihr Skalarprodukt ist es trotzdem." Mit
Seite, und danach wieder eine Frage.

Der Fall für Teil 2 kommt aus dem Buch oder ist so einfach, dass die Person ihn selbst
nachrechnen kann. Ein Fall, den sie Claude glauben muss, beweist ihr nichts.

---

## 4. Die Hilfeleiter an einem Beispiel

Frage: „Was müsste ein Paketfilter wissen, um eine Antwort von einem Angriff zu
unterscheiden?" Antwort: „Keine Ahnung."

| Stufe | So klingt sie |
|---|---|
| 1 Verkleinern | „Wann kommt überhaupt eine Antwort von aussen herein?" |
| 2 Konkret machen | „Dein Rechner ruft eine Webseite ab. Was geht hinaus, und was kommt zurück?" |
| 3 Auswahl | „Muss der Filter dafür mehr über das einzelne Paket wissen oder über das, was vorher hinausging? Welches, und warum?" |
| 4 Fundstelle | „Lies im Buch den ersten Absatz zu zustandsbehafteten Filtern, S. ... Was merkt sich der Filter dort?" |
| 5 Erklären | „Ein einfacher Paketfilter prüft jedes Paket für sich und weiss nicht, was vorher hinausging. Ein zustandsbehafteter merkt sich ausgehende Anfragen eine Zeit lang und lässt ein Paket von aussen nur durch, wenn es zu einer passt. Was passiert also mit einem Paket, zu dem es keine Anfrage gab?" |

Pro Nachricht eine Stufe. Auch Stufe 5 endet mit einer Frage, in der die Person das
Erklärte benutzt: Erst dann zeigt sich, ob die Erklärung angekommen ist.

Sagt die Person statt „keine Ahnung" ausdrücklich „Tipp", bringt schon Stufe 1 ein Stück
Inhalt mit, etwa: „Fangen wir bei der Anfrage an: Dein Rechner schickt sie an den
Webserver. Was kommt danach von aussen zurück, und woher?" Ein Tipp, der nur eine kleinere
Frage ist, fühlt sich wie ein verweigerter Tipp an.

---

## 5. Rückmeldungen

| Antwort | schwach | stark |
|---|---|---|
| richtig | „Super, genau!" | „Ja, an den Port, von dem die Anfrage kam. Was heisst das für die Regel im Filter?" |
| teilweise richtig | „Fast!" | „Port 80 stimmt für den Webserver, von dort kommt die Antwort. An welchen Port im Firmennetz geht sie?" |
| falsch, erster Versuch | „Nicht ganz. Eigentlich ist es so: ..." und ein Absatz | eine Frage mit Gegenbeispiel oder Folge: „Wenn er das könnte, was müsste er sich dann von der ausgehenden Anfrage gemerkt haben?" |
| falsch, nach zwei Versuchen | weiter Fragen stellen | „Das stimmt nicht: Ein einfacher Paketfilter kennt keine Verbindungen, er prüft jedes Paket für sich (S. ...). Woran könnte er dann eine Antwort erkennen?" |

Die starke Rückmeldung sagt, **welcher Teil** stimmt, und geht mit einer Frage weiter. Ein
Lob ohne Inhalt sagt der Person nicht, worauf sie bauen kann.

---

## 6. Ein Dialog, vorher und nachher

Die Person versteht den Unterschied zwischen einfachem und zustandsbehaftetem Paketfilter
nicht.

**Vorher**: erklärt statt gefragt.

> **Person:** Sparring zum zustandsbehafteten Paketfilter. Ich verstehe nicht, was der
> anders macht als ein normaler.
>
> **Claude:** Gerne! Ein normaler Paketfilter prüft jedes Paket einzeln anhand von Regeln
> zu Adressen und Ports. Für Antworten muss er deshalb ganze Portbereiche öffnen. Ein
> zustandsbehafteter Paketfilter merkt sich ausgehende Anfragen und lässt nur passende
> Antworten durch. Hast du dazu noch Fragen?
>
> **Person:** Nein, macht Sinn, danke.

Die Person hat eine weitere Fassung der Notiz gelesen und „macht Sinn" gesagt. Ob sie den
Filter versteht, weiss danach niemand, auch sie selbst nicht.

**Nachher**: sokratisch.

> **Person:** Sparring zum zustandsbehafteten Paketfilter. Ich verstehe nicht, was der
> anders macht als ein normaler.
>
> **Claude:** Wir machen das sokratisch: Ich erkläre nicht, ich frage, und du antwortest in
> eigenen Worten. „Weiss nicht" ist eine gute Antwort, und du kannst jederzeit Tipp,
> Auflösen oder Stopp sagen. Fangen wir beim normalen Paketfilter an: Wonach entscheidet
> er, ob ein Paket durchkommt?
>
> **Person:** Nach Regeln, zum Beispiel nach IP-Adresse und Port.
>
> **Claude:** Ja, nach Angaben im Kopf des Pakets. Nimm einen Fall: Ein Rechner im
> Firmennetz ruft eine Webseite ab, und die Antwort des Webservers kommt von aussen herein.
> Welche Regel braucht der Filter, damit sie durchkommt?
>
> **Person:** Eingehend Port 80 erlauben?
>
> **Claude:** Port 80 ist der Port des Webservers, von dort kommt die Antwort. An welchen
> Port im Firmennetz geht sie?
>
> **Person:** Keine Ahnung, an irgendeinen?
>
> **Claude:** An den Port, von dem die Anfrage kam. Den wählt der Client beim
> Verbindungsaufbau selbst, einen hohen über 1023. Was heisst das für die Regel im Filter?
>
> **Person:** Dann müsste man alle hohen Ports von aussen aufmachen. Das klingt nicht gut.
>
> **Claude:** Wer käme dann ausser der Antwort noch herein?
>
> **Person:** Jeder, der von aussen etwas an einen hohen Port schickt. Auch wenn innen nie
> jemand gefragt hat.
>
> **Claude:** Genau, auch Pakete, zu denen es nie eine Anfrage gab. Was müsste der Filter
> wissen, um nur die echten Antworten durchzulassen?
>
> **Person:** Dass vorher eine Anfrage rausging. Er müsste sich die Anfragen also merken?
>
> **Claude:** Das ist die Idee des zustandsbehafteten Filters. Was macht er dann mit einem
> Paket von aussen, zu dem es keine gemerkte Anfrage gibt?
>
> **Person:** Er lässt es nicht durch, weil nichts dazu passt.
>
> **Claude:** Ja. Fass zusammen, in zwei, drei Sätzen: Was unterscheidet ihn vom normalen
> Paketfilter?
>
> **Person:** Der normale schaut jedes Paket für sich an und muss deshalb für Antworten
> ganze Portbereiche offen lassen. Der zustandsbehaftete merkt sich die ausgehenden
> Anfragen und lässt von aussen nur rein, was zu einer davon passt.
>
> **Claude:** Das trägt. Jetzt ein neuer Fall: Ein Rechner fragt per UDP einen DNS-Server
> an. UDP kennt keinen Verbindungsaufbau. Kann der zustandsbehaftete Filter die Antwort
> trotzdem erkennen, und woran?

Was den zweiten Dialog ausmacht:

- Jede Nachricht von Claude endet mit genau einer Frage.
- Was sich nicht erschliessen lässt (welchen Port der Client wählt), sagt Claude direkt. Den
  Gedanken, der das Konzept trägt (der Filter muss sich die Anfrage merken), findet die
  Person.
- Auf „Port 80?" folgt kein Absatz, sondern der richtige Teil und eine genauere Frage.
- Die Zusammenfassung stammt von der Person. Claude hält sie gegen die Kernaussagen.
- Der Prüfstein am Schluss ist ein Fall, der im Gespräch nicht vorkam.

# Gesamtbild Studien-Gehirn

> **Arbeitsstand, nicht freigegeben.** Dies ist weder Spezifikation noch Entscheidung. Hier sammelt der Architekt mit dem Owner das Bild des ganzen Produkts. Daraus entsteht das Leitbild in der Spezifikation, und zwar erst, wenn der Owner „passt“ sagt (ARBEITSSTRUKTUR §6a, §11).

Zuletzt: 26.11.2026, Claude (Architekt), aus dem Leitbild-Gespräch.

**Wozu dieses Dokument?** Damit alle Bereiche am selben Bild arbeiten. Es beantwortet drei Fragen:
- Was soll das Produkt als Ganzes sein?
- Welche Funktionen braucht es dafür?
- Wie weit ist jede davon?

Die lernwissenschaftlichen Grundlagen und Algorithmus-Kandidaten stehen in [`LERNGRUNDLAGEN.md`](LERNGRUNDLAGEN.md).

**Drei Ebenen, sauber getrennt**

| Ebene | Was steht dort | Kennung |
|---|---|---|
| Owner | Was der Owner gesagt oder entschieden hat, mit Quelle | O1, O2, … |
| Abgeleitet | Anforderungen, die aus Owner-Aussagen folgen, jeweils mit Herleitung | A1, A2, … |
| Forschung | Befunde und Algorithmus-Kandidaten, mit Gegenargumenten, ohne Festlegung | in `LERNGRUNDLAGEN.md` |

**Quellen-Kürzel**
- **G** = Leitbild-Gespräch vom 26.11.2026
- **E…** = [`ux/DESIGN-ENTSCHEIDUNGEN.md`](ux/DESIGN-ENTSCHEIDUNGEN.md)
- **MK** = [`ux/MARKENKERN.md`](ux/MARKENKERN.md)
- **ZL** = Zusammenfassung des Design-Gesprächs zum Lernen: [`ux/ZUSAMMENFASSUNG-LERNEN-CHAT.md`](ux/ZUSAMMENFASSUNG-LERNEN-CHAT.md). E34 bis E37 sind dort zitiert. Ihre Einträge für `DESIGN-ENTSCHEIDUNGEN.md` liegen auf dem Branch `claude/design-abgrenzung` und sind noch nicht auf main.

---

## 1. Der Kern

Das Studien-Gehirn ist **ein zusammenhängendes System, keine Sammlung von Funktionen** (O1).

Am Anfang stand der Zettelkasten: Wissen als Netz verknüpfter Gedanken, nicht als Stapel einzelner Definitionen (O2). Dieses Netz liegt unter der Oberfläche. Es ist immer da und immer einsehbar (O3). Es wächst aus drei Quellen:
- dem Stoff der Vorlesungen
- den eigenen Gedanken
- freiwillig auch aus dem eigenen Leben (O4, O5)

Gelernt wird am Netz, nicht nur an Karteikarten (O7). Die App bewertet, was man kann, und **die Verbindungen gehören dazu** (O6). Das Wissen bleibt dasselbe. Wie und wie anspruchsvoll es abgefragt wird, hängt davon ab, wann und wo man die App öffnet (O8, O10). Das Ziel ist Flow: Die Aufgabe passt zum eigenen Können und zur eigenen Verfassung (O9).

Was dran ist, entscheidet die App über Erwartungswerte (O11):
- Was hast du wahrscheinlich vergessen?
- Wann brauchst du es wieder?
- Was hattest du heute?
- In welcher Lage bist du gerade?

Dabei ist sie ein **Begleiter**. Sie übernimmt den Überblick, das Denken bleibt bei dir (O18). Sie misst Erfolg an deiner Lage, nicht an einer festen Leistung (O15).

**Der Kreislauf**

```
   Vorlesung erfassen ──▶ Netz wächst ──▶ Lernen am Netz ──▶ Lernstand
          ▲              (Stoff, eigene    (Form je nach      (Konzepte und
          │               Gedanken,         Situation)         Verbindungen)
          │               Leben)                                    │
          │                                                         ▼
   Vorbereitung ◀──── Begleiter wählt den nächsten Schritt ◀── Erwartungswerte
   (Bahn, Schreibtisch)  (begründet, lernt aus Abweichen)      (Vergessen, Bedarf,
                                                                Tageslage)
```

Jeder Bereich hängt an diesem Kreislauf. Eine Funktion, die ihn nicht speist oder nicht aus ihm liest, ist verdächtig.

---

## 2. Was der Owner gesagt hat (O)

Wörtliche oder eng geordnete Aussagen. Wird etwas geändert, bleibt die alte Fassung stehen und wird als ersetzt markiert.

### Lernen und Wissen
| # | Aussage | Quelle |
|---|---|---|
| O1 | Alles, was in der App passiert, ist ein zusammenhängendes System. | G |
| O2 | Ausgangspunkt ist die Zettelkasten-Methode: ein verknüpftes Wissensnetz statt einfach nur Definitionen lernen. Verknüpfte Gedanken bleiben länger im Kopf. | G |
| O3 | Das Netz liegt unter der Oberfläche, muss aber einsehbar sein. Man kann sich auch selbst entscheiden, Dinge anzuschauen. Es ist immer noch eine Wissensdatenbank. | G |
| O4 | Der Zettelkasten geht über die Datenbank hinaus. Ein großer Teil sind eigene Gedanken, Gedanken zu Themen, auch persönliche Daten. | G |
| O5 | Verbindungen zum eigenen Leben, zu dem, was man ohnehin tut, sind wertvoller und leichter zu merken. Sie sind freiwillig und kommen zusätzlich. Eine persönliche Erfahrung zu ergänzen ist eine sinnvolle Methode, sich mit einem Thema auseinanderzusetzen. | G |
| O6 | Ein Bewertungssystem, das im Vergleich zu anderen die Verbindungen mitbewertet. | G |
| O7 | Lernstrategien statt nur Karteikarten, „die mein Wissen gar nicht stärken“. | G |
| O8 | Es gibt Lernmomente mit unterschiedlichen Zielen. Am Schreibtisch ist man bereit für Anspruchsvolles, abends im Bett geht es darum, überhaupt etwas zu machen statt TikTok. | G, MK §1–2, E9 |
| O9 | Flow: Wie gut stimmt mein Wissen mit der Abfrage überein? | G |
| O10 | Das Wissen ist immer da. Die Art der Abfrage und die Anforderung der Aufgaben ändern sich, je nachdem, wann die App geöffnet wird. | G |
| O11 | Wir arbeiten mit Erwartungswerten: Wann vergesse ich wahrscheinlich was? Welche Tagessituation ist gerade? Welche Vorlesungen hatte ich heute? Wann brauche ich es wieder? | G |
| O12 | Gelernt wird in verknüpften Themengebieten, nicht in Blöcken und Modulen. Verknüpfungen abzufragen steigert die Leistung, auch wenn die Frage nicht genau das Thema trifft. | G |
| O31 | Eine Verbindung sitzt ab der Stufe, auf der man in einer themenübergreifenden Aufgabe **selbst** darauf kommt, welche Themen gebraucht werden („erst das, dann das andere“), und die Aufgabe dann lösen kann. | G |
| O36 | Wer in einer Aufgabe die richtigen Themen erkennt, aber an der Ausführung scheitert: Die Verbindung sitzt. Am tiefsten sitzt sie aber erst, wenn man die Aufgabe auch lösen kann, weil sie dann mit der Problemlösung verknüpft ist. *These, Befundlage in §10.4.* | G (27.11.) |
| O32 | Kein Etikett wie „beherrscht“, sondern ein **Zahlenwert**. Eine Kategorie ist zu allgemein und kann verfälschen, und darunter leiden besonders die Funktionen, die darauf aufbauen. | G (27.11.) |
| O33 | Es braucht **verschiedene Bewertungskriterien**, die unterschieden werden, zum Beispiel „Zusammenhang fehlt“ gegenüber „Aufgabenlösung“. | G (27.11.) |
| O34 | Zum Konzept der verschiedenen Lernsituationen gehört: Je nach Situation kann auch **einfach nur die Abfrage** wichtig sein. | G (27.11.) |
| O30 | Ob eine Verbindung sitzt, zeigt sich auf zwei Arten, und die eine sagt deutlich mehr als die andere. Aussagekräftig ist eine Frage, die zwei benachbarte Informationen verknüpft. Zwei Dinge einzeln zu verstehen, die nebeneinanderstehen, beweist dagegen nicht in jedem Fall, dass man die Verbindung beherrscht. | G |

### Der Begleiter und die Situationen
| # | Aussage | Quelle |
|---|---|---|
| O14 | „Die App ist mein Studium. Ich habe alles, was ich brauche, an einem Ort.“ Nicht kommerziell, der Erfolg misst sich nicht an der Nutzungszeit. | MK, E21 |
| O15 | Erfolg ist relativ. Er misst sich daran, wie wahrscheinlich es war, in dieser Lage überhaupt etwas zu tun. Schon die kleinste Aufgabe ist mehr als nichts. | E15 |
| O16 | Die Schwierigkeit passt sich an, in den ersten Minuten an die Situation, danach steigend. Die App lernt dafür aus dem Verhalten. | E16 |
| O17 | Schwächen dürfen sichtbar sein, wenn man durch sie geführt wird. | E11 |
| O18 | Die Denkleistung liegt immer beim Nutzer. Hilfen sind Hinweise, nie Lösungen. Das Feedback trennt, was man allein geschafft hat und wo man Hilfe hatte. | E29 |
| O19 | Bei Fehlern nennt er zuerst, was am Ansatz richtig war, dann die genaue Fehlerstelle, dann einen Hinweis zum eigenen Aha. Die Rückmeldung ist konkret und abwechslungsreich. | E27, E30 |
| O20 | Gelobt werden Anstrengung, selbst hergestellte Zusammenhänge und der Versuch, sich etwas selbst zu erschließen. Das Lob passt zur Anforderung. | E13 |
| O21 | Folgt man seinem Vorschlag nicht, ist das eine Messung, keine Hürde. Er erklärt seine Gründe, bietet einen anderen sinnvollen Weg an und unterstützt am Ende den eigenen Weg. Er tritt sicher auf und ändert seine Meinung durch Daten, nicht durch Druck. | E20, E25, E26, E28 |
| O22 | Immer erreichbar, nie aufdringlich. Er meldet sich nur, wenn er nichts Geplantes oder Nachvollziehbares unterbricht. | E31, E34 (ZL) |
| O23 | Fortschritt zeigt sich durch Taten. Was man gemacht hat, bleibt immer sichtbar. Eine laufende Serie darf verfallen. | E32, MK §3, E18 offen |
| O24 | In der Vorlesung: Ruhe und Sicherheit, „du verpasst auf keinen Fall etwas“, „schau mal, da hattest du das schon mal“. | MK §1–3 |
| O25 | In der Bahn: Routine, Kopf aufwecken, gewappnet sein. Er sagt, was drankommt und womit zu rechnen ist. Das fließt in die Vorlesung über. | MK §2–3, E22 |
| O26 | Im Bett: leicht und spielerisch, keine kognitiv anspruchsvollen Aufgaben, beim Schließen Sicherheit für den nächsten Tag. | MK §2 |
| O27 | Im TikTok-Moment: ein Banner mit einem Score, der nur Wachstum zeigt, ohne Text, dazu eine leichte oder frisch gelernte Frage. | E35–E37 (ZL) |
| O28 | Im Urlaub ist schon das Öffnen ein Erfolg. | E8 |
| O29 | Geräte: iPhone (Bett, Bahn, Banner), iPad (Mitschreiben), MacBook (Schreibtisch, Überblick). | MK §1, E23 offen |

### Arbeitsweise
| # | Aussage | Quelle |
|---|---|---|
| O13 | Begründen statt auswählen. Algorithmen werden hergeleitet und mit Konzepten belegt, die psychologisch tragen und auf Lernstrategien anwendbar sind. Ein funktionierendes Produkt geht vor schnellem Fertigwerden. Das Gesamtprodukt bleibt im Blick. | G |
| O35 | Alles, was im Gespräch besprochen wird, wird festgehalten, auch die Herleitungen und Zwischenergebnisse (§10). | G (27.11.) |

---

## 3. Situationen und Alltagsmomente

Die Spezifikation kennt **Alltagsmomente** M1–M13: *was* man tut (01 §8). Das Design-Gespräch hat **Situationen** erarbeitet: *in welcher Lage* man ist. Beides braucht das Produkt. Eine Situation bestimmt Ziel und Anspruch, ein Moment bestimmt die Handlung.

| Situation | Gerät | Lage | Ziel des Lernens | Passende Momente | In der Spezifikation heute |
|---|---|---|---|---|---|
| **Schreibtisch** | MacBook | spontan, „von 0 auf 100“ | tiefes Wissen, fordernd, nicht überfordernd. Sofort ein überzeugender nächster Schritt | M7, M8, M9, M10 | Planer, „Jetzt sinnvoll“, Hochleistungszeiten |
| **Bett** | iPhone | müde | leicht, spielerisch, Auffrischen statt Doomscrolling, Sicherheit für morgen | M1 | „leicht ab 20:00“ |
| **Bahn** | iPhone | keine Lust | Routine, aktivieren, auf die heutige Vorlesung vorbereiten | M1, M12 | Vorbereitungs-Check (nur bei Defiziten) |
| **Vorlesung** | iPad, MacBook | Stress, Flut | Mitschreiben, Ruhe, Nachschlagen auf Abruf, nichts geht verloren | M2–M6 | gut abgedeckt (Phase 1) |
| **TikTok-Moment** | iPhone | Impuls | eine Frage in Sekunden, Wachstum sehen | – | fehlt |
| **Urlaub, lange Pause** | offen | geringste Wahrscheinlichkeit | Öffnen ist Erfolg, Wiedereinstieg ohne Rückstand | M11 | kein Rückstand (LP9) |
| **Vorlesungsfreie Zeit** | offen | noch keine Erfahrung | offen | – | Klausurmodus, Erhaltungsmodus |

---

## 4. Abgeleitete Anforderungen (A)

Jede Anforderung nennt, aus welchen Owner-Aussagen sie folgt. **Stand** heißt, was die Spezifikation oder der Code dazu heute haben. Die Begründung aus der Forschung steht in `LERNGRUNDLAGEN.md`.

### 4.1 Wissensnetz (Bereich wissen)
| # | Anforderung | aus | Stand |
|---|---|---|---|
| A1 | Das Netz kennt mehr als Konzepte. Es gibt **eigene Gedanken** und **persönliche Erfahrungen** als eigene Knoten, gleichwertig verknüpfbar mit Konzepten. | O2, O4, O5 | fehlt. Knoten sind nur `concept`, eigene Gedanken nur Abschnitte einer Konzeptnotiz (03, 04 BIB-01) |
| A2 | Jede Verbindung trägt eine **Aussage**, warum zwei Dinge zusammenhängen: ein Satz mit Beleg, nicht nur ein Typ. Damit ist die Verbindung selbst abfragbar und bewertbar, nicht nur über eine einzelne Karte. Das ist eine Gestaltungsentscheidung, keine zwingende Folge. Gestützt wird sie durch W2 in `LERNGRUNDLAGEN.md`. | O6, O12, LP8 | fehlt. `concept_relation` hat nur `kind`, `confidence` und `confirmed`. Abfragen geht heute nur über die Kartenart `relation` |
| A3 | Das Netz ist von überall einsehbar und durchsuchbar, als Konzeptansicht, Graph und Suche. Zum Lernen ist das nie Voraussetzung. | O3, O22, O24 | teilweise: Konzeptansicht und Suche gebaut, Graph nur spezifiziert (BIB-02, -06, SUC-01) |
| A4 | Persönliche Verbindungen legt nur der Nutzer an. Die KI schlägt fachliche Verbindungen vor, nie persönliche. Persönliches bleibt lokal und gehört zum Export. | O5, LP12 | fehlt |
| A5 | Eine persönliche Erfahrung zu ergänzen wird als Aufgabe angeboten, nie verlangt. | O5, O7 | fehlt |
| A6 | Neuer Stoff wird in der Nacharbeitung an das bestehende Netz gehängt, über Fächer und Semester hinweg. | O2, O12, LP10 | teilweise: Inbox mit Beziehungsvorschlägen, Fächerbrücken als Kennzeichen (NAC-06, BIB-09) |

### 4.2 Lernstand (Bereich lernen)
| # | Anforderung | aus | Stand |
|---|---|---|---|
| A7 | **Verbindungen haben einen eigenen Lernstand**, nicht nur Konzepte. Er besteht aus **mehreren Zahlenwerten**, einem je Kriterium, jeweils mit Unsicherheit. Eine Kategorie ist er nicht (§10). | O6, O30 bis O33 | fehlt. Die Kartenart `relation` (Stufe 4) ist spezifiziert, aber ohne Stand an der Verbindung und nicht gebaut |
| A8 | Ein Lernereignis kann mehrere Konzepte und Verbindungen betreffen. Eine Verbindungsaufgabe wirkt auch auf die beteiligten Konzepte, und das Modell bildet das ab. Die Forschung knüpft das an Bedingungen (W2), deshalb ist offen, wie stark diese Wirkung ist (Offene Frage 2). | O12 | fehlt. FSRS behandelt jede Karte unabhängig |
| A9 | Der Lernstand trennt **Erinnern** von **Verstehen und Anwenden**. | O7, E9 | teilweise: Stufen 1–4 mit Deckeln in Mastery (06 §2.1), nicht gebaut |
| A10 | **Hilfe** wird im Lernstand und im Feedback getrennt erfasst. Eine Lösung mit Hinweis zählt anders als eine ohne. | O18 | fehlt |
| A11 | Jedes Konzept hat **Bedarfszeitpunkte**: die nächste Vorlesung, die darauf aufbaut, eine Übung, eine Klausur. Sie sind die Grundlage für „wann brauche ich es wieder“. | O11 | teilweise: Dringlichkeit nutzt Vorlesungen in 72 h und Prüfungen (06 §2.4) |

### 4.3 Aufgaben als Lernstrategien (Bereich lernen)
| # | Anforderung | aus | Stand |
|---|---|---|---|
| A12 | Es gibt einen **Katalog von Aufgabenarten**, die Lernstrategien abbilden, nicht nur Karten. Jede Art beschreibt: geistigen Aufwand, Dauer, Gerät und Eingabe, Bewertbarkeit, betroffene Knoten und Verbindungen, Begründung. | O7, O8 | teilweise: 9 Kartentypen, Feynman, Übungsmodus, Probeklausur spezifiziert. Gebaut nur `basic` und `cloze` |
| A13 | **Dieselbe Wissenseinheit** ist in mehreren Formen abfragbar, von leicht bis anspruchsvoll. Die Form wird erst beim Öffnen gewählt. | O10 | teilweise: mehrere Karten je Konzept, aber jede Karte ist eine feste Form |
| A14 | Offene Antworten bekommen eine Rückmeldung nach O19. Sie ist belegt, die Hinweise sind gestuft, und die Lösung kommt nie zuerst. | O18, O19 | teilweise: KI-Note und Fehleranalyse spezifiziert (LRN-05, -06), Form der Rückmeldung fehlt |

### 4.4 Situation und Auswahl (Bereiche lernen, organisation, plattform)
| # | Anforderung | aus | Stand |
|---|---|---|---|
| A15 | Beim Öffnen **schätzt die App die Situation**, und zwar aus Signalen, die lokal ohnehin da sind: Gerät, Uhrzeit, Kalender (vor oder nach einer Vorlesung, Zeit bis zum nächsten Termin), die heutigen Vorlesungen, die letzte Lernzeit und der Verlauf der laufenden Sitzung. | O8, O10, O11 | teilweise: Uhrzeit-Regeln und freie Minuten (06 §4.5). Gerät und heutiger Stoff als Inhalt fehlen |
| A16 | Jede Situation hat ein **eigenes Ziel und einen eigenen Anspruch**. Inhalt und Aufgabenform werden so gewählt, dass die Schwierigkeit zum Können und zur Lage passt. | O9, O16, E9 | fehlt |
| A17 | **Einstieg:** In den ersten Minuten richtet sich der Anspruch nach der Situation, danach steigt er. | O16 | fehlt |
| A18 | Die **Schwierigkeit** wird pro Nutzer und Aufgabe aus dem eigenen Verhalten gelernt. | O16, O21 | teilweise: FSRS-Schwierigkeit pro Karte, Optimierer spezifiziert |
| A19 | Die Auswahl folgt dem **erwarteten Nutzen je Minute**. Dazu gehören die Wahrscheinlichkeit des Vergessens bis zum Bedarf, die Wichtigkeit und die Wirkung der Aufgabenform. | O11 | teilweise: Priorität, Weakness, Readiness-Erwartungswert (06 §2–3) |
| A20 | Gemischt wird **themenübergreifend über das Netz**, nicht Modul für Modul. Wie genau gemischt wird, steht in W10. | O12 | teilweise: Mischung verschiedener Konzepte (06 §3.2), nicht netzbasiert |
| A21 | Jeder Vorschlag hat eine **abrufbare Begründung**. Wer abweicht, liefert ein Signal, aus dem die App lernt. | O21 | teilweise: Begründungstexte im Planer (06 §4.3). Lernen aus Abweichungen fehlt |
| A22 | **Erfolg relativ:** Die App kennt aus der eigenen Nutzung, wie wahrscheinlich in einer Situation überhaupt gelernt wird, und bewertet Erfolg daran. | O15, O28 | fehlt |

### 4.5 Um die Vorlesung herum (Bereiche vorlesung, organisation, lernen)
| # | Anforderung | aus | Stand |
|---|---|---|---|
| A23 | **Vorbereitung vor der Vorlesung** (Bahn): Fragen zu den Voraussetzungen *und* zum Stoff, der heute drankommt. Er sagt, was drankommt. Dafür braucht es die Folien vorab, etwa aus Moodle. | O25 | teilweise: Vorbereitungs-Check nur bei schwachen Voraussetzungen (PLN-03), nicht gebaut |
| A24 | **In der Vorlesung** wird nichts abgefragt (LP5). Nachschlagen und der Verweis „da hattest du das schon mal“ sind auf Abruf da. | O24 | teilweise: Suche in der Session (DSH-07). Der Verweis auf Vorwissen fehlt |
| A25 | **Nach der Vorlesung** gibt es eine Nacharbeitung, die verknüpft (siehe A6) und den Lernstand anlegt. | O2, Z4 | teilweise: Nacharbeitung spezifiziert (NAC-05), nicht gebaut |

### 4.6 Fortschritt und Präsenz (Bereiche gestaltung, lernen)
| # | Anforderung | aus | Stand |
|---|---|---|---|
| A26 | Fortschritt erscheint als **Geschichte des Getanen**, die nie verloren geht. Sie ist getrennt von einer laufenden Serie. Was gemessen wird, muss ehrlich sein. | O23, O27 | Spannung: LP9 und der Feature-Katalog schließen Serien aus, E18 ist offen |
| A27 | **Mitteilungen** kommen nur, wenn nichts unterbrochen wird. Ein Banner enthält genau eine Frage. | O22, O27 | fehlt |
| A28 | **Wiedereinstieg** nach einer Pause ohne Rückstand und ohne negatives Wort. | MK, LP9 | teilweise: kein Rückstand in der Wiederholung (06 §3.2) |

### 4.7 Plattform (Bereich plattform)
| # | Anforderung | aus | Stand |
|---|---|---|---|
| A29 | **iPhone** für Bett, Bahn und Banner. | O29 | **widerspricht** 01 §2 und §6 (nur Mac und iPad, Betrieb lokal auf dem Mac). E23 offen |
| A30 | Lernen geht **offline** auf jedem mobilen Gerät und wird später abgeglichen. | O29, LP3 | teilweise: Offline-Wiederholung nur fürs iPad spezifiziert (LRN-17) |
| A31 | Alle Verhaltens- und Situationsdaten bleiben **lokal**. | 01 §4, LP12 | als Grundsatz vorhanden |

---

## 5. Funktionslandkarte des ganzen Produkts

Die Karte geht den Kreislauf aus §1 entlang. **Stand:** ✅ gebaut · 🟡 teilweise · 📄 nur spezifiziert · 🆕 neu aus diesem Gespräch, noch nicht in der Spezifikation · ⚠️ widerspricht der Spezifikation.

Quelle für den Baustand: Bestandsaufnahme vom 26.11.2026 aus Spezifikation, `plaene/PHASE-2-STAND.md` (13.11.), `VERTRAEGE.md` §21, den `STAND.md` und Stichproben im Code. Keine Funktion ist bisher durch eine echte Vorlesung abgenommen.

### Erfassen (vorlesung)
| Funktion | Situation | Stand | Quelle |
|---|---|---|---|
| Ein-Tipp-Start, Auto-Stopp, Absturzschutz | Vorlesung | ✅ | SES-01 bis -05 |
| Mitschreiben auf dem iPad, Strichformat, Sync | Vorlesung | ✅ (Format v2 gemergt, #388) | INK, SYN |
| Audio in Stücken | Vorlesung | ✅ | AUD-01, -02 |
| Marker ❓ ⚠️ 🔗, Tafel-Foto | Vorlesung | 🟡 (am Mac ja, iPad fehlt) | DSH-05, INK |
| Verpasste Vorlesung importieren | – | 📄 | SES-06 |

### Netz wächst (wissen)
| Funktion | Situation | Stand | Quelle |
|---|---|---|---|
| Transkript, Konzepte, Zusammenfassung | nach der Vorlesung | 🟡 | NAC-01, -08 |
| Inbox: neue Konzepte, Zusammenführen, Beziehungen, Karten | Schreibtisch | 🟡 | NAC-06 |
| Vault als Markdown, Obsidian | – | 📄 | BIB-01, -05 |
| Fächerbrücken | – | 🟡 | BIB-09 |
| Eigene Gedanken als Knoten | überall | 🆕 | A1 |
| Persönliche Erfahrung als Knoten | überall | 🆕 | A1, A4 |
| Verbindung mit Aussage und Beleg | – | 🆕 | A2 |

### Nachschlagen („er ist da“, wissen)
| Funktion | Situation | Stand | Quelle |
|---|---|---|---|
| ⌘K-Suche | überall | 🟡 | SUC-01 |
| Konzeptansicht | Schreibtisch | 🟡 | BIB-02 |
| Graph | Schreibtisch | 📄 | BIB-06 |
| Frag deine Vorlesung (nur eigenes Material, mit Quelle) | Schreibtisch | 📄 | SUC-02 |
| Vorwissen-Verweis in der Vorlesung auf Abruf | Vorlesung | 🆕 | A24 |

### Lernen am Netz (lernen)
| Funktion | Situation | Stand | Quelle |
|---|---|---|---|
| Tägliche Wiederholung mit FSRS und Zeitbudget | überall | 🟡 (`basic`, `cloze`, ohne Priorisierung) | LRN-03 |
| Karten verwalten, Karte von Hand | Schreibtisch | ✅ | LRN-16, B5 |
| Weitere Kartentypen (offen, Rechnen, Verbindung, …) | je nach Art | 📄 | LRN-01 |
| Lernsitzung für neue Konzepte | nach der Vorlesung | 📄 | LRN-04 |
| KI-Bewertung offener Antworten mit Rückmeldung nach O19 | Schreibtisch | 📄 (Ton 🆕) | LRN-05, -06, A14 |
| Feynman-Modus, Übungsmodus, Probeklausur | Schreibtisch | 📄 | LRN-11, -13, -14 |
| Aufgabenkatalog als Lernstrategien | alle | 🆕 | A12, A13 |
| Persönliche Erfahrung ergänzen als Aufgabe | alle | 🆕 | A5 |
| Vorbereitung auf die heutige Vorlesung | Bahn | 🆕 (Vorläufer PLN-03 📄) | A23 |
| Banner mit einer Frage | TikTok-Moment | 🆕 | A27 |
| Wiederholung offline mobil | Bett, Bahn | 📄 (nur iPad) | LRN-17, A30 |

### Lernstand und Messen (lernen)
| Funktion | Situation | Stand | Quelle |
|---|---|---|---|
| Beherrschung pro Konzept mit Unsicherheit | – | 📄 | 06 §2.1, §2.2 |
| Lernstand pro Verbindung | – | 🆕 | A7 |
| Wirkung über mehrere Knoten, geprüft an eigenen Daten | – | 🆕 | A8 |
| Hilfe getrennt erfasst | – | 🆕 | A10 |
| Klausur-Readiness mit Prognose | Schreibtisch | 📄 | LRN-12, 06 §2.5 |
| Schwierigkeit pro Nutzer kalibriert | – | 🟡 (FSRS je Karte) | A18 |

### Begleiter wählt den nächsten Schritt (lernen, organisation)
| Funktion | Situation | Stand | Quelle |
|---|---|---|---|
| Situation beim Öffnen schätzen | alle | 🆕 (Vorläufer 06 §4.5 📄) | A15 |
| Anspruch je Situation, Einstieg leicht, dann steigend | alle | 🆕 | A16, A17 |
| Auswahl nach erwartetem Nutzen je Minute | alle | 🟡 (Priorität 📄) | A19 |
| Mischung über das Netz | alle | 🟡 | A20 |
| „Jetzt sinnvoll“ mit Begründung | Schreibtisch | 📄 | PLN-02 |
| Lernen aus Abweichungen („Ich mache etwas anderes“) | alle | 🆕 | A21 |
| Erfolg relativ zur Lage | alle | 🆕 | A22 |
| Wochenplan, stille Neuplanung, Tagesbriefing, Tagesabschluss | Schreibtisch | 📄 | PLN-01 bis -09 |

### Organisation (organisation)
| Funktion | Situation | Stand | Quelle |
|---|---|---|---|
| Semester, Module, Folien, PDF | – | ✅ | ORG-01, -02, -04 |
| Stundenplan per ICS | – | ✅ | KAL-01, -02 |
| Moodle lesen, abgleichen, Aktionen | – | 🟡 (Abgaben offen #289) | MDL |
| Übungsblätter zerlegen, Altklausuren | Schreibtisch | 📄 | ORG-03, -06, LRN-15 |
| Folien vorab für die Vorbereitung bereitstellen | Bahn | 🆕 | A23 |

### Fortschritt und Präsenz (gestaltung, lernen)
| Funktion | Situation | Stand | Quelle |
|---|---|---|---|
| Geschichte des Getanen, sichtbar und unverlierbar | alle | 🆕 | A26 |
| Serie, die verfallen darf | – | ⚠️ offen (E18, LP9) | A26 |
| Wachstums-Score im Banner | TikTok-Moment | 🆕 | O27 |
| Mitteilungen ohne Unterbrechung | Bett, Bahn | 🆕 | A27 |

### Plattform (plattform)
| Funktion | Situation | Stand | Quelle |
|---|---|---|---|
| Backups, Wiederherstellung, Papierkorb | – | ✅ | DAT-01, -02, -04 |
| Export (Vault, Vollexport) | – | 📄 | DAT-03 |
| KI-Kosten sichtbar und begrenzt | – | ✅ | DAT-05 |
| iPhone-App | Bett, Bahn, Banner | ⚠️ | A29, E23 |

---

## 6. Was das für die Bereiche heißt

**Zuerst, weil es blockiert: das iPhone.**
- Bett, Bahn und Banner laufen auf dem iPhone. Das sind drei der Situationen, in denen sich die App laut Owner von anderen unterscheidet.
- Die Spezifikation kennt nur Mac und iPad und den Betrieb lokal auf dem Mac (01 §2, §6). E23 ist offen.
- Ohne iPhone fehlen diesen drei Situationen das Gerät. Hinzu kommen Folgefragen: Wie erreicht das iPhone den Mac unterwegs? Was geht offline? Wie kommen Mitteilungen ohne Server?
- Entschieden sein muss sie, bevor lernen die Situationen spezifiziert. Das Leitbild-Gespräch kann vorher weiterlaufen.

| Bereich | Was das Gesamtbild von ihm braucht |
|---|---|
| **wissen** | Neue Knotenarten (A1), Verbindungen mit Aussage (A2), Einsehbarkeit (A3), Trennung persönlich und fachlich (A4), Verknüpfen in der Nacharbeitung (A6), Vorwissen-Verweis (A24). Das sind Änderungen am Datenmodell, also Sache des Architekten. |
| **lernen** | Lernstand für Verbindungen (A7, A8), Erinnern und Verstehen getrennt (A9), Hilfe (A10), Bedarf (A11), Aufgabenkatalog (A12, A13), Rückmeldung (A14), Situation und Auswahl (A15 bis A22). Das ist der Kern des Pilots. |
| **vorlesung** | liefert, was heute drankam (Konzepte, Marker, Zeitpunkte), als Eingang für Situation und Vorbereitung. Vorwissen-Verweis auf Abruf ohne Störung (A24, LP5). |
| **organisation** | Stundenplan und Moodle als Quelle für Bedarfszeitpunkte (A11), heutige Vorlesungen (A15) und Folien vorab (A23). |
| **plattform** | iPhone (A29), offline mobil (A30), lokale Verhaltensdaten (A31), Mitteilungen (A27), KI-Kosten für die Bewertung offener Antworten (A14). |
| **gestaltung** | Begleiter, Ton der Rückmeldung (A14), Fortschritt und Serie (A26), Banner (A27), Wiedereinstieg (A28). Die Abgrenzung (MK §4) ist in Arbeit: E34 bis E37 liegen auf dem Branch `claude/design-abgrenzung`, offen sind ignorierte Mitteilungen und wofür er nicht lobt. |

---

## 7. Abgleich mit der Spezifikation

### Was schon trägt
- **Kartenarten:** 04 (LRN-01) kennt `relation` als Stufe 4 „Verknüpfen“, dazu `open` und `calc`. Ihre Startdauern stehen in 06 §3.1.
- **Mastery:** Sie hat Stufengewichte und Deckel gegen Scheinwissen. Konzepte, auf die andere aufbauen, zählen in die Wichtigkeit.
- **Planer:** Er kennt Hochleistungszeiten, „leicht ab 20:00“ und kurze Lücken.
- **Erwartungswerte:** Die Readiness rechnet geplante Wiederholungen bereits als Erwartungswert. Das ist ein Ansatz, auf dem O11 aufbauen kann.

### Was fehlt
- **Verbindungen:** Sie haben keinen eigenen Lernstand (A7) und tragen keine Aussage (A2).
- **Eigene Knoten:** Eigene Gedanken und persönliche Erfahrungen sind keine Knoten (A1).
- **Situationsmodell:** Es geht nicht über Uhrzeit und freie Minuten hinaus. Gerät, heutiger Stoff und Verfassung fehlen (A15).
- **Kalibrierung:** Die Schwierigkeit wird nicht kalibriert, über die FSRS-Schwierigkeit je Karte hinaus (A16 bis A18).
- **Erfolg relativ und Lernen aus Abweichungen:** beides fehlt (A21, A22).
- **Ausbaustand:** Gebaut ist davon fast nichts. Im Code gibt es nur `basic` und `cloze`, Selbstbewertung und eine Warteschlange ohne Priorisierung.
- **Tote Verweise:** 06 verweist auf `docs/LERNMODELL.md` als „Hintergrund und Begründung“. Diese Datei gibt es nicht. `LERNGRUNDLAGEN.md` könnte diese Rolle übernehmen.

### Was sich reibt
Diese Punkte werden nicht hier entschieden, sondern im Gespräch.

| Owner-Bild | Spezifikation | Worin die Reibung liegt |
|---|---|---|
| iPhone für Bett, Bahn, Banner (O29) | nur Mac und iPad (01 §2) | siehe §6 |
| Serie darf verfallen, Geschichte bleibt (O23) | keine Streaks (LP9, Nicht-Ziele, Feature-Katalog) | Ist eine Serie, die verfallen darf, ein Streak im Sinne von LP9? |
| Bett „spielerisch“ (O26), Duolingo-Aussehen (E17) | Nicht-Ziel „Lernspiele“, „keine Gamification“ | Wo endet spielerisches Aussehen, wo beginnt Gamification? |
| Gefühl, bestens vorbereitet zu sein, „ob es stimmt oder nicht“ (ZL, Vorlesung) | ehrliche Readiness (LP9, Z6) | Woher kommt das Sicherheitsgefühl, ohne dass die App etwas Unwahres behauptet? |
| Begleiter in der Vorlesung (O24) | keine KI-Ausgaben während der Session (LP5) | verträglich, solange alles nur auf Abruf kommt |
| Vier Säulen nebeneinander (01 §1) | – | O1 sieht einen Kreislauf, die Vision zählt vier Dinge auf |
| Lernen am Netz (O7) | Karten als Grundeinheit des Lernstands (06 §2.1) | Das Netz ist heute nur Quelle für Karten, nicht Gegenstand des Lernens |

---

## 8. Offene Fragen, in der Reihenfolge des Gesprächs

Eine nach der anderen. Jede wird begründet beantwortet, nicht ausgewählt (O13).

1. ~~Was heißt es, **eine Verbindung zu können**?~~ Im Kern beantwortet durch O30 bis O34, siehe §10. Offen sind noch die Fragen 1a bis 1c.
   - 1a. Welche Kriterien genau, und gelten für einzelne Konzepte dieselben?
   - 1b. In welcher Situation ist nur die Abfrage wichtig, und wie gewichtet jede Situation die Kriterien?
   - 1c. Wie wird aus mehreren Zahlen eine Anzeige, ohne dass doch wieder ein Etikett entsteht?
2. Wie stark wirkt eine Verbindungsaufgabe auf die beteiligten Konzepte, und **woran prüfen wir das** an deinen eigenen Daten?
3. Woran erkennt die App die **Situation**, ohne dich bei jedem Öffnen zu fragen?
4. Wie misst die App, ob eine Aufgabe **im Flow** lag?
5. Wie bringen wir **leicht und wirksam** in Bett und Banner zusammen?
6. Woher kommt das **Sicherheitsgefühl** vor und in der Vorlesung, ohne dass die Prognose unehrlich wird?
7. Was misst der **Wachstums-Score**, damit „zeigt nur Wachstum“ wahr bleibt?
8. **iPhone:** ja oder nein, und mit welchen Folgen für den Betrieb? Das entscheidet der Owner, der Architekt legt die Folgen vor. Die Frage muss vor der Spezifikation der Situationen beantwortet sein (§6).
9. Wie viel **KI-Bewertung** offener Antworten ist bezahlbar, und was geht lokal?

## 9. Stand des Leitbild-Gesprächs

| Datum | Was geklärt ist |
|---|---|
| 26.11.2026 | O1 bis O13 gesagt. Persönliche Verbindungen sind freiwillig und kommen zusätzlich (O5). Arbeitsweise O13. Das Design-Gespräch ist als Quelle eingeflossen. **Noch unbestätigt:** dass die KI nie persönliche Verbindungen vorschlägt (A4). Claude hat das so zurückgespiegelt, der Owner hat es weder bestätigt noch verworfen. |
| 26.11.2026 | Offene Frage 1 begonnen: O30. Claude hat Stufen der Aussagekraft für Verbindungsaufgaben begründet. Die Belege aus der Gedächtnisforschung sind noch nicht geprüft und stehen deshalb noch nicht in `LERNGRUNDLAGEN.md`. |
| 26.11.2026 | Offene Frage 1 im Kern beantwortet: O31. Offen ist noch, ob das Erkennen allein schon für die Verbindung zählt, wenn die Ausführung scheitert. |
| 27.11.2026 | O32 bis O35. Der Lernstand besteht aus Zahlen statt Etiketten, aus mehreren Kriterien, gewichtet je nach Situation. Damit ist auch die Frage vom Vortag beantwortet: Das Erkennen zählt für die Verbindung, die Ausführung für das Konzept (§10.3). Claudes Vorschlag, „beherrscht“ als Status erst ab Stufe 5 zu vergeben, ist ersetzt durch O32. |

## 10. Ergebnisse aus dem Gespräch

Hier steht, was im Gespräch hergeleitet wurde (O35). **Owner** heißt, der Owner hat es gesagt oder bestätigt. **Claude** heißt, Claude hat es begründet und der Owner hat es noch nicht ausdrücklich bestätigt. Die Quellen stehen in `LERNGRUNDLAGEN.md` §1.7, dort ist auch vermerkt, was noch ungeprüft ist.

### 10.1 Woran man eine Verbindung erkennt (Claude, 26.11.)

Einzelne Inhalte und Beziehungen zwischen Inhalten speichert das Gedächtnis zum Teil getrennt (W28). Deshalb beweist es nichts über die Verbindung, zwei Dinge einzeln zu können (Owner, O30). Wie aussagekräftig eine Aufgabe ist, hängt davon ab, **wie viel die Frage schon verrät**:

| Stufe | Aufgabe | Was die Frage verrät | Was sie zeigt |
|---|---|---|---|
| 1 | beide Dinge einzeln können | alles | nichts über die Verbindung |
| 2 | erkennen, dass A und B zusammengehören | beide Dinge und die Frage nach der Verbindung | wenig, denn Raten und Vertrautheit reichen oft (W29) |
| 3 | zu A die Verbindung B selbst finden | A | *dass* es die Verbindung gibt |
| 4 | erklären, warum A und B zusammenhängen | beide Dinge | Verständnis, wenn man gefragt wird |
| 5 | Aufgabe lösen, die A und B braucht, ohne sie zu nennen | nichts | Verbindung selbst bemerken und anwenden (W30) |
| 6 | eine nie gelernte Verbindung A–C über B erschließen | nichts | Wissen ist zu einem Netz zusammengewachsen (W31) |

**Owner, O31:** Eine Verbindung sitzt ab Stufe 5.

### 10.2 Warum Stufe 5 der richtige Maßstab ist (Claude, 26.11.)
- **Blockweises Üben verrät das Thema.** Beim Lernen nach Kapiteln sagt das Kapitel, welches Verfahren dran ist. Gemischtes Üben zwingt dazu, das Verfahren selbst zu wählen (W32). Das ist die Fähigkeit aus O31. Es gibt O12 („themenübergreifend statt in Modulen“) eine schärfere Begründung als das Mischen allein (W10).
- **Die Klausur fragt so.** Klausuraufgaben nennen selten das Thema (W11).

### 10.3 Folgerungen
| # | Folgerung | Stand |
|---|---|---|
| F1 | Der Lernstand einer Verbindung ist **kein Etikett**, sondern eine Reihe von Zahlenwerten, einer je Kriterium, mit sichtbarer Unsicherheit. | Owner (O32) |
| F2 | Die Kriterien werden getrennt. Mindestens **Zusammenhang** (Verbindung erkannt) und **Aufgabenlösung** (ausgeführt) sind auseinanderzuhalten. | Owner (O33) |
| F3 | Eine themenübergreifende Aufgabe wird **in zwei Teilen** bewertet. Das **Erkennen** der nötigen Themen zählt für die Verbindung, die **Ausführung** für das jeweilige Konzept. Sonst wird der Fehler dem Falschen zugeschrieben. Das passt zur Fehlerstelle aus E27 und zu den Fehlertypen der Spezifikation („Voraussetzung fehlt“, „Verwechslung“, 03 `error_record`). | Claude, folgt aus O33 |
| F4 | **Ein Hinweis senkt die Stufe.** Verrät der Begleiter die Verbindung, etwa mit „Denk an X“, zählt die Antwort für Stufe 4, nicht 5. | Claude, folgt aus O18 und E29 |
| F5 | **Jede Aufgabenart liefert Belege für bestimmte Kriterien**, und zwar unterschiedlich stark. Eine Antwort auf Stufe 2 sagt über die Verbindung wenig, eine auf Stufe 5 viel. | Claude |
| F6 | **Je Situation zählen andere Kriterien.** In manchen Situationen ist nur die Abfrage wichtig. Jede Funktion liest den Wert, den sie braucht: Die Auswahl im Bett braucht den Abrufwert, die Klausur-Readiness braucht Erkennen und Lösen. | Owner (O34), Ausgestaltung offen (Frage 1b) |
| F7 | Bett, Bahn und Banner liefern höchstens Stufe 3. Sie halten Verbindungen frisch und bereiten vor. Belege für Stufe 5 entstehen am Schreibtisch, passend zu E9. | Claude |
| F8 | Stufe 5 sieht je nach Art der Verbindung anders aus: <br>• *baut auf* und *angewendet in*: Abfolge „erst das, dann das“ <br>• *Gegensatz* und Verwechselbares: entscheiden, welches Konzept hier gilt <br>• *Beispiel für*: ein neues Beispiel selbst einordnen | Claude |
| F9 | Aufgaben auf Stufe 5 sind teuer, weil sie Zeit, eine KI-Bewertung des Lösungswegs und gute Aufgaben brauchen. Quellen sind Übungsblätter, Altklausuren und von der KI erzeugte Fälle mit Beleg und prüfbarem Lösungsweg (LP8). Der Wert auf Stufe 5 beruht deshalb auf wenigen Ereignissen, und seine Unsicherheit muss sichtbar bleiben. | Claude |
| F10 | Auch Verbindungen werden vergessen. Jeder Wert braucht eine zeitliche Entwicklung wie FSRS (K1), sonst veraltet er unbemerkt. | Claude |
| ~~F0~~ | ~~„Beherrscht“ als Status erst über Stufe 5~~ | ⛔ ersetzt durch F1 (O32) |

### 10.4 These: Erst das Lösen verankert die Verbindung am tiefsten (Owner, O36; geprüft am 27.11.)

**Befundlage** (LERNGRUNDLAGEN W34 bis W42)
- Keine Studie prüft die These direkt.
- **Indirekt dafür:** Problemlösen baut Wissen zu Handlungsregeln um (W34). Experten ordnen nach Prinzipien (W35). Beziehung und Einzelheit zusammen werden am besten behalten (W36). Erst probieren, dann erklärt bekommen fördert den Transfer (W37).
- **Einschränkend:** „Tiefe“ lässt sich nur über das Behalten messen (W38). Der Gewinn kommt vor allem aus Abruf und Rückmeldung (W39). Auch ein Fehlschlag mit Rückmeldung hilft (W40). Anfänger lernen besser aus Lösungsbeispielen (W41).

| # | Folgerung | Stand |
|---|---|---|
| F11 | Die These wird **an deinen eigenen Daten geprüft**, nicht angenommen. Verglichen wird, wie lange eine Verbindung behalten wird nach (1) erkannt und gelöst, (2) erkannt, gescheitert und mit Rückmeldung zum eigenen Aha geführt, (3) nur erklärt (Stufe 4). | Claude |
| F12 | Ein Fehlschlag mit guter Rückmeldung wird nicht automatisch schwächer gezählt als ein Erfolg. Wie viel er zählt, entscheiden die Daten aus F11. Das passt zur Fehlerreaktion in E27. | Claude |
| F13 | **Spannung:** Anfänger lernen aus Lösungsbeispielen besser (W41). E29 sagt aber „Hilfen sind Hinweise, nie Lösungen“. Offen ist, ob ein durchgerechnetes Beispiel *vor* der eigenen Aufgabe mit E29 vereinbar ist. | offen, Frage an den Owner |

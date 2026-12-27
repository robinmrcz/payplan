# PayPlan – Fachregeln

**Version 1.0** · Stand 27.12.2026 · Westbogen Maschinenbau GmbH

Dieses Dokument legt fest, wie PayPlan fachlich rechnet und entscheidet. Bei der Programmierung und beim Testen gilt: Was hier steht, ist verbindlich. Aussehen und Technik der Anwendung sind nicht Teil dieses Dokuments.

## So ist das Dokument zu lesen

Jede Regel hat eine feste Nummer (z. B. FR-31), auf die sich Code, Tests und Bericht beziehen können. Nummern werden nie neu vergeben. Die Spalte „Art“ zeigt, woher eine Regel stammt:

| Art | Bedeutung |
|---|---|
| **V** | **Vorgabe** aus den Unterlagen. Nicht veränderbar. |
| **F** | **Festlegung** von uns, weil die Unterlagen die Stelle offenlassen. Änderbar, dann mit neuer Version. |

Quellen: **EA** = Entwicklungsauftrag, **ZR** = Zahlungsrichtlinie, **EM** = E-Mail der Finanzleitung. Für Berechnungen gilt laut EA die Zahlungsrichtlinie.

---

## 1 Offene Stellen, die das Team bestätigen sollte

Bei diesen Punkten waren mehrere Lösungen vertretbar. Die gewählte Lösung gilt, bis das Team sie ändert.

| Nr. | Offene Frage | Festlegung in Version 1 | Alternative | Regel |
|---|---|---|---|---|
| 1 | Was geschieht mit Vormerkungen und Ausschlüssen, wenn eine neue Rechnungsdatei geladen wird? | Sie werden nach einem Hinweis verworfen. | Bei gleicher Rechnungs-ID behalten. Gefahr: Fremde Daten nutzen oft dieselben IDs. | FR-49 |
| 2 | Was wird angezeigt, wenn das Geld für Vormerkungen nicht reicht? | Die Berechnung endet an diesem Zahllauf. Frühere Läufe sind nur vorläufig sichtbar. | Mit negativem freiem Betrag weiterrechnen. | FR-46 |
| 3 | Womit werden die Folgen einer manuellen Änderung verglichen? | Mit dem gültigen Plan direkt vor der Änderung. | Immer mit dem rein automatischen Plan. | FR-50 |
| 4 | Darf eine gesperrte Rechnung zusätzlich ausgeschlossen werden? | Nein, sie bleibt ohnehin offen. | Erlauben, ohne Wirkung. | FR-41 |
| 5 | Kann eine Simulation als neuer Ausgangsplan übernommen werden? | Nein, sie wird nur beendet. | Schaltfläche „Übernehmen“. | FR-66 |
| 6 | Was gilt für Eingänge mit Datum vor dem 11.01. oder nach dem 22.01.? | Zulässig, aber nicht mitgerechnet, mit Hinweis. | Als Fehler ablehnen. | FR-22 |
| 7 | Welcher Betrag ist „der Betrag, den wir überweisen können“ (EM)? | Summe aller vier Läufe, dazu der Endbestand am 22.01. | Nur der Betrag des ersten Laufs. | FR-53 |

---

## 2 Begriffe

| Begriff | Bedeutung |
|---|---|
| Startbestand | Eingegebener Kontostand vor den Eingängen des 11.01.2027 |
| Reserve | Betrag, der jederzeit auf dem Konto bleiben muss |
| Anfangsbestand | Kontostand eines Laufs einschließlich seiner neuen Eingänge, vor Zahlungen |
| Endbestand | Kontostand eines Laufs nach allen Zahlungen |
| Freie Mittel | Kontostand minus Reserve |
| Rabatt | Auf Cent gerundeter Skontobetrag einer Rechnung |
| Zahlbetrag | Rechnungsbetrag, bei gültigem Skonto abzüglich Rabatt |
| Vormerkung | Manuelle Festlegung einer Rechnung auf genau einen Zahllauf |
| Ausschluss | Manuelle Festlegung, eine Rechnung im gesamten Zeitraum nicht zu zahlen |
| Vorgabe (manuell) | Oberbegriff für Vormerkung und Ausschluss |
| Automatikplan | Plan ohne manuelle Vorgaben |
| Ausgangsplan | Aktueller Plan außerhalb einer Simulation, einschließlich manueller Vorgaben |

---

## 3 Daten einlesen und prüfen (FA01, FA02)

### 3.1 Dateiformat

| Regel | Art | Inhalt |
|---|---|---|
| FR-01 | V | Es gibt drei Dateien: Offene_Posten, Lieferantenstamm, Zahlungseingaenge. Format: UTF-8, Trennzeichen Semikolon. Kopfzeile und Spaltenfolge müssen genau der Vorgabe entsprechen (EA 3). |
| FR-02 | F | Eine unsichtbare UTF-8-Kennung am Dateianfang (BOM), Windows- und Linux-Zeilenenden, vollständig leere Zeilen und Felder in Anführungszeichen werden akzeptiert. Leerzeichen am Rand eines Feldes werden entfernt. |
| FR-03 | F | Eine Zeile mit zu vielen oder zu wenigen Feldern ist ein Fehler. |
| FR-04 | V | Die Zahl der Zeilen ist nicht festgelegt. Kleinere Datensätze müssen funktionieren (EA 3). |
| FR-05 | F | Eine Datei nur mit Kopfzeile ist zulässig. Ohne Rechnungen entsteht ein Plan ohne Zahlungen, mit Hinweis. |
| FR-06 | F | Geplant wird erst, wenn alle drei Dateien geladen sind. |

### 3.2 Feldregeln

| Regel | Art | Feld | Zulässig |
|---|---|---|---|
| FR-07 | V | Alle Pflichtfelder | Alle Felder außer Skonto_bis müssen gefüllt sein. |
| FR-08 | V | ID in Spalte 1 | Eindeutig innerhalb der Datei. |
| FR-09 | F | Alle IDs | Werden als Text behandelt. Groß- und Kleinschreibung sowie führende Nullen zählen. |
| FR-10 | V | Lieferanten_ID der Rechnung | Muss im Lieferantenstamm vorhanden sein. Mehrere Rechnungen je Lieferant sind erlaubt. |
| FR-11 | F | Lieferant ohne Rechnung, doppelter Name | Zulässig. |
| FR-12 | V | Datumsfelder | TT.MM.JJJJ. |
| FR-13 | F | Datumsfelder | Tag und Monat zweistellig, das Datum muss im Kalender existieren (31.02. ist ein Fehler). |
| FR-14 | V | Beträge, Prozentsätze | Dezimalkomma, höchstens zwei Nachkommastellen, kein Tausenderpunkt, keine Einheit. Zulässig sind `5000`, `5000,5` und `5000,50`. Unzulässig sind `5.000,00` und `5000 €`. |
| FR-15 | V | Zahlsperre, Geschaeftskritisch | JA oder NEIN. |
| FR-16 | F | Zahlsperre, Geschaeftskritisch | Nur in Großbuchstaben. |
| FR-17 | V | Rechnungsdatum | Spätestens 11.01.2027. |
| FR-18 | V | Faelligkeit | Frühestens am Rechnungsdatum, darf nach dem 22.01.2027 liegen. |
| FR-19 | V | Skonto_Prozent | Von 0 (einschließlich) bis unter 100. |
| FR-20 | V | Skonto_bis | Bei 0 % leer. Sonst Pflicht und zwischen Rechnungsdatum und Fälligkeit, jeweils einschließlich. |
| FR-21 | V | Rechnungen und Eingänge | Betrag größer als 0. |
| FR-22 | F | Datum eines Eingangs | Eingänge vor dem 11.01. (bereits im Startbestand) und nach dem 22.01. sind kein Fehler. Sie werden nicht mitgerechnet und als Hinweis angezeigt. |

### 3.3 Umgang mit Fehlern

| Regel | Art | Inhalt |
|---|---|---|
| FR-23 | V | Mit ungültigen Daten entsteht kein gültiger Plan (EA 3). |
| FR-24 | F | Schon ein einziger Fehler verhindert die Planung. Fehlerhafte Zeilen werden nie still ausgelassen. |
| FR-25 | F | Alle Fehler werden auf einmal gemeldet, nicht nur der erste. |
| FR-26 | F | Jede Meldung nennt Datei, Zeile (Kopfzeile = Zeile 1), Spalte, ID, gefundenen Wert und die erwartete Eingabe in verständlicher Sprache. |
| FR-27 | F | Nach jeder Korrektur werden alle drei Dateien vollständig neu geprüft. Das gilt für Korrekturen in der Anwendung ebenso wie für neu geladene Dateien. |
| FR-28 | F | Hinweise (FR-05, FR-22) verhindern die Planung nicht. |

---

## 4 Startwerte (FA03)

| Regel | Art | Inhalt |
|---|---|---|
| FR-29 | V | Startwerte des Ausgangsfalls: Kontostand 44.500,00 €, Reserve 15.000,00 €. Beide sind änderbar. |
| FR-30 | V | Beide Werte dürfen 0 sein. Die Reserve darf den Startbestand nicht übersteigen. Gleichstand ist erlaubt. |

Für die Eingabe gilt das Zahlenformat aus FR-14 (F). Negative Werte sind unzulässig.

---

## 5 Zahlungen automatisch planen (FA04)

### 5.1 Zahlläufe und Eingänge

| Regel | Art | Inhalt |
|---|---|---|
| FR-31 | V | Es gibt vier Zahlläufe mit den Zeiträumen der folgenden Tabelle. Der 25.01. dient nur als Grenze, an ihm wird nicht gezahlt. |
| FR-32 | V | Fristen gelten nach Kalendertagen. Wochenenden verschieben nichts. |
| FR-33 | F | Am Zahltag werden erst die Eingänge gebucht, dann die Zahlungen. |

| Lauf | Zahltag | Neue Eingänge vom | Überfällig: Fälligkeit vor | Unmittelbar fällig: Fälligkeit | K5: Skontofrist endet | K5: Fälligkeit ab |
|---|---|---|---|---|---|---|
| 1 | 11.01. | 11.01. | 11.01. | 11.–14.01. | 11.–14.01. | 15.01. |
| 2 | 15.01. | 12.–15.01. | 15.01. | 15.–17.01. | 15.–17.01. | 18.01. |
| 3 | 18.01. | 16.–18.01. | 18.01. | 18.–21.01. | 18.–21.01. | 22.01. |
| 4 | 22.01. | 19.–22.01. | 22.01. | 22.–24.01. | 22.–24.01. | 25.01. |

### 5.2 Kategorie bestimmen

**FR-34 (V):** Jede offene Rechnung erhält in jedem Lauf genau eine Kategorie. Geprüft wird von oben nach unten, der erste Treffer gilt.

| Kategorie | Bedingung | Reihenfolge innerhalb der Kategorie |
|---|---|---|
| K1 | Überfällig, Lieferant geschäftskritisch | Früheste Fälligkeit, dann Rechnungs-ID |
| K2 | Überfällig, sonstiger Lieferant | wie K1 |
| K3 | Unmittelbar fällig, Lieferant geschäftskritisch | wie K1 |
| K4 | Unmittelbar fällig, sonstiger Lieferant | wie K1 |
| K5 | Fällig frühestens am nächsten Zahltag, Skontofrist endet vor dem nächsten Lauf | Höchster Rabatt in Euro, dann Rechnungs-ID |
| K6 | Alle übrigen | Wird nicht automatisch gezahlt |

| Regel | Art | Inhalt |
|---|---|---|
| FR-35 | F | Auch gesperrte, ausgeschlossene und vorgemerkte Rechnungen erhalten eine Kategorie, solange sie offen sind. Sie nehmen aber nicht an der automatischen Reihenfolge teil. |
| FR-36 | V/F | Die Rechnungs-ID wird aufsteigend als Text verglichen (V). Verglichen wird Zeichen für Zeichen, unabhängig von Spracheinstellungen (F). „R10“ steht damit vor „R2“. |

### 5.3 Zahlbetrag und Skonto

| Regel | Art | Inhalt |
|---|---|---|
| FR-37 | V | Skonto gilt **in jeder Kategorie**, wenn der Zahltag nicht nach Skonto_bis liegt. Rabatt = Rechnungsbetrag × Skontosatz, je Rechnung kaufmännisch auf Cent gerundet (ab 0,5 Cent aufwärts). Zahlbetrag = Rechnungsbetrag − Rabatt. Sonst ist der volle Betrag zu zahlen. |
| FR-38 | F | Gerechnet wird in ganzen Cent, nie mit Kommazahlen des Computers. So entstehen keine versteckten Rundungsfehler. |

**Beispiel:** R012 ist am 11.01. fällig, die Skontofrist endet am selben Tag. In Lauf 1 ist die Rechnung K3, nicht K5. Skonto gilt trotzdem: 8.360,25 € × 2 % = 167,205 €, gerundet 167,21 €. Zahlbetrag: 8.193,04 €.

### 5.4 Ablauf eines Zahllaufs

**FR-39 (V):** Jeder Lauf folgt diesen Schritten:

1. Neue Eingänge zum letzten Bestand addieren.
2. Freie Mittel berechnen.
3. Alle Vormerkungen dieses Laufs gemeinsam prüfen und zahlen (Kapitel 6).
4. Alle übrigen, nicht gesperrten und nicht ausgeschlossenen Rechnungen aus K1 bis K5 der Reihe nach je einmal prüfen. Für spätere Läufe vorgemerkte Rechnungen warten.
5. Ist der Zahlbetrag kleiner oder gleich den freien Mitteln, wird vollständig gezahlt. Die freien Mittel sinken sofort.
6. Reichen die Mittel nicht, bleibt die Rechnung ganz offen. **Danach wird die nächste Rechnung geprüft.**

**FR-40 (V):** Teilzahlungen gibt es nicht. Frühere Läufe reservieren kein Geld für spätere.

Daraus folgt: Eine kleinere Rechnung mit niedrigerem Rang kann bezahlt werden, obwohl eine größere mit höherem Rang offen bleibt. Das ist gewollt und muss in der Begründung erkennbar sein. In Lauf 1 des Ausgangsfalls wird R013 (K4) bezahlt, während R012 und R029 (K3) offen bleiben.

---

## 6 Zahlungen manuell anpassen (FA05)

| Regel | Art | Inhalt |
|---|---|---|
| FR-41 | V/F | Gesperrte und ausgeschlossene Rechnungen dürfen nicht vorgemerkt werden (V). Gesperrte Rechnungen nehmen gar keine Vorgabe an (F). |
| FR-42 | F | Je Rechnung gibt es höchstens eine Vorgabe. „Vorziehen“ und „Verschieben“ bedeuten beide: für einen bestimmten Lauf vormerken. Eine neue Vormerkung ersetzt die alte. Ein Ausschluss ersetzt eine Vormerkung. Ein Ausschluss muss erst aufgehoben werden, bevor vorgemerkt werden kann. |
| FR-43 | V | Vormerken ist in jeder Kategorie möglich, auch in K6. |
| FR-44 | V | Eine vorgemerkte Rechnung wird vor ihrem Termin nicht gezahlt, auch wenn sie überfällig wird oder Skonto verliert. |
| FR-45 | V | Am Termin haben alle Vormerkungen gemeinsam Vorrang vor der Automatik. Skonto und Reserve gelten unverändert. |
| FR-46 | V/F | Übersteigt die Summe der vorgemerkten Zahlbeträge die freien Mittel, ist der Plan ungültig. Angezeigt werden Termin und Fehlbetrag (V). Fehlbetrag = Summe der vorgemerkten Zahlbeträge − freie Mittel. Keine Vormerkung dieses Laufs wird gezahlt und die Berechnung endet dort. Frühere Läufe gelten als vorläufig. Kennzahlen für den Gesamtplan werden nicht ausgewiesen (F). |
| FR-47 | V | Vorgaben lassen sich aufheben. Danach entscheidet wieder die Automatik. |
| FR-48 | V | Jede Änderung löst eine vollständige Neuberechnung ab Startbestand und ursprünglichen Rechnungsbeträgen aus. Ergebnisse früherer Entwürfe fließen nie ein. |
| FR-49 | F | Wird eine neue Datei Offene_Posten geladen, werden alle Vorgaben nach einem Hinweis verworfen. Bei Korrekturen in der Anwendung und beim Laden der beiden anderen Dateien bleiben sie erhalten. Wird eine Rechnung durch Korrektur gesperrt, entfällt ihre Vorgabe mit Hinweis. |

### Folgen erkennen, bevor zugesagt wird

**FR-50 (F, Bedarf aus EM):** Vor dem Übernehmen einer Vorgabe zeigt PayPlan den Vergleich zwischen dem gültigen Plan direkt davor und dem Plan mit der Änderung. Gibt es davor keinen gültigen Plan, dient der Automatikplan als Vergleich. Der verwendete Vergleichsplan wird benannt.

Der Vergleich zeigt mindestens:

- Rechnungen, die **später** oder **gar nicht mehr** bezahlt werden, mit Lieferant sowie altem und neuem Termin
- Rechnungen, die früher oder neu bezahlt werden
- Änderung bei genutztem und verlorenem Skonto, je Rechnung und in Summe
- Änderung von Überweisungssumme, Endbestand und Fristtreue
- bei einem ungültigen Plan Termin und Fehlbetrag statt des Vergleichs

**Beispiel:** R012 wird für den 11.01. vorgemerkt. R012, R029 und R022 werden dadurch schon am 11.01. statt am 15.01. bezahlt. Dafür wartet R026 (Hellweger Werkzeugbau KG) bis zum 15.01. statt zum 11.01. Das genutzte Skonto steigt von 234,15 € auf 609,37 €.

---

## 7 Entscheidungen begründen (FA06)

**FR-51 (V):** Für jede offene Rechnung und jeden Lauf werden Kategorie, Entscheidung mit Grund, Überweisung, genutztes Skonto und verbleibender Betrag ausgewiesen.

**FR-52 (F):** Es gilt genau einer dieser Gründe. Bei mehreren möglichen Gründen gilt der oberste.

| Code | Entscheidung | Grund, den die Anwendung nennt |
|---|---|---|
| G1 | offen | Rechnung ist gesperrt |
| G2 | offen | Rechnung wurde manuell ausgeschlossen |
| G3 | offen | Für einen späteren Zahllauf vorgemerkt (Datum nennen) |
| G4 | nicht entschieden | Geld reicht für die Vormerkungen nicht (Termin und Fehlbetrag nennen) |
| G5 | bezahlt | Manuell für diesen Lauf vorgemerkt |
| G6 | bezahlt | Automatisch, Kategorie K1 bis K5 (Kategorie erklären) |
| G7 | offen | Noch kein Handlungsbedarf (K6) |
| G8 | offen | Freie Mittel reichen nicht. Zu nennen sind Zahlbetrag, freie Mittel zum Zeitpunkt der Prüfung und fehlender Betrag. |

Der verbleibende Betrag ist nach Zahlung 0,00 €, sonst der volle Rechnungsbetrag ohne Skontoabzug (F). Nach der Zahlung zählt eine Rechnung nicht mehr als offener Posten. Spätere Läufe zeigen nur „bezahlt am …“ (F).

---

## 8 Plan bewerten (FA07)

### 8.1 Kennzahlen

| Regel | Art | Kennzahl | Berechnung |
|---|---|---|---|
| FR-53 | F | Auf einen Blick (EM) | Summe der Überweisungen aller vier Läufe und Endbestand am 22.01. |
| FR-54 | V/F | Je Zahllauf | Neue Eingänge, Anfangsbestand, Überweisungen, Endbestand, freie Mittel (V). Freie Mittel = Endbestand − Reserve, also nach den Zahlungen (F). |
| FR-55 | V | Niedrigster Stand | Kleinster Wert aus Startbestand und den vier Endbeständen. |
| FR-56 | V | Genutztes Skonto | Summe der tatsächlich abgezogenen Rabatte. |
| FR-57 | V | Verlorenes Skonto | Summe aller ungenutzten Rabatte mit Fristende vom 11.01. bis einschließlich 22.01. Jeder zählt einmal, auch bei Sperre. |
| FR-58 | F | Verlorenes Skonto, Abgrenzung | Ausgeschlossene, unbezahlte und zu spät bezahlte Rechnungen zählen mit. Fristen vor dem 11.01. oder nach dem 22.01. zählen nicht als Verlust. |
| FR-59 | V/F | Fristtreue | Anzahl bezahlt bis einschließlich Fälligkeit und Anzahl später bezahlt, getrennt (V). Unbezahlte Rechnungen zählen in keiner der beiden Gruppen (F). |
| FR-60 | V/F | Offene Posten | Anzahl und Betrag nach Lauf 4, einschließlich gesperrter (V) und ausgeschlossener (F) Rechnungen. Betrag = voller Rechnungsbetrag (F). |
| FR-61 | V/F | Davon-Angaben | Anzahl und Betrag für geschäftskritische Lieferanten sowie für Fälligkeit bis einschließlich 22.01. (V). Eine Rechnung kann in beiden Gruppen stehen, deshalb werden sie nicht addiert (F). |

### 8.2 Kontrollrechnungen

**FR-62 (F):** Für jeden gültigen Plan muss immer gelten:

1. Startbestand + berücksichtigte Eingänge − Überweisungen = Endbestand von Lauf 4
2. Überweisungen + genutztes Skonto + offene Posten = Summe aller Rechnungsbeträge
3. Jeder Endbestand ist mindestens so hoch wie die Reserve
4. Jede Rechnung wird höchstens einmal bezahlt, gesperrte und ausgeschlossene nie

---

## 9 Szenarien (FA08)

| Regel | Art | Inhalt |
|---|---|---|
| FR-63 | V/F | Veränderbar sind Startbestand, Reserve und erwartete Eingänge (V). Ein Eingang kann im Datum verschoben, im Betrag geändert oder als „fällt aus“ markiert werden (F). |
| FR-64 | F | Ein Eingang darf nicht vor den 11.01. verschoben werden, sonst verschwände er aus der Rechnung. Liegt er nach dem 22.01., zählt er nicht mehr. Der Betrag muss größer als 0 sein, für 0 dient „fällt aus“. |
| FR-65 | V/F | Beim Beenden gelten wieder Eingänge, Kontostand, Reserve und manuelle Vorgaben von vor der Simulation (V). Dazu wird beim Start der gesamte Stand gesichert (F). |
| FR-66 | F | Eine Simulation startet nur aus einem gültigen Plan. Es gibt immer nur eine. Manuelle Vorgaben sind darin änderbar, Dateien und Rechnungsdaten nicht. Eine Übernahme in den Ausgangsplan ist in Version 1 nicht vorgesehen. |
| FR-67 | F | Die Simulation wird mit dem Ausgangsplan verglichen, mit denselben Angaben wie in FR-50. |

**Abgrenzung:** Eine Änderung nach FR-29 gilt dauerhaft für den Ausgangsplan. Eine Änderung in der Simulation gilt nur bis zu deren Ende.

---

## 10 Planstatus

**FR-68 (V/F):** Frühere Ergebnisse müssen als solche erkennbar sein (V, EA 3), und es muss klar sein, mit welcher Planung gearbeitet wird (V, EM). Dafür gilt genau einer dieser Zustände (F):

| Status | Wann | Was sichtbar ist |
|---|---|---|
| Kein Plan | Dateien fehlen, noch nichts berechnet | Keine Ergebnisse |
| Gültig | Daten fehlerfrei, alle Vormerkungen bezahlbar | Plan und Kennzahlen |
| Ungültig | Geld reicht für Vormerkungen nicht (FR-46) | Termin, Fehlbetrag, vorläufige frühere Läufe |
| Veraltet | Daten oder Eingaben wurden geändert und sind fehlerhaft oder noch nicht neu berechnet | Letzter Plan nur mit deutlicher Kennzeichnung |

Zusätzlich ist immer erkennbar, ob **Ausgangsplan** oder **Simulation** angezeigt wird.

---

## 11 Allgemeine Regeln

| Regel | Art | Inhalt |
|---|---|---|
| FR-69 | V | Gleiche Daten, Parameter und Vorgaben ergeben immer dasselbe Ergebnis. Die Reihenfolge der CSV-Zeilen spielt keine Rolle. |
| FR-70 | F | Das Tagesdatum des Computers wird nie verwendet. „Heute“ in der E-Mail ist der 11.01.2027. |
| FR-71 | V | Daten werden lokal und nur für die Dauer der Sitzung verarbeitet. Keine Datenbank, keine Bank- oder ERP-Anbindung. |
| FR-72 | V | Alle Zahlungen sind Vorschläge. PayPlan löst keine Überweisung aus. |
| FR-73 | F | Zahltage, Grenzdatum und Kategorien stehen im Code an einer zentralen Stelle, damit die Auftragsänderung vom 13.01.2027 leicht einzubauen ist. In der Oberfläche sind sie nicht änderbar. |

---

## 12 Kontrollwerte für den Ausgangsfall

Automatikplan mit 44.500,00 € Startbestand, 15.000,00 € Reserve und ohne manuelle Vorgaben. Die Anwendung muss diese Werte exakt erreichen.

| Lauf | Neue Eingänge | Anfangsbestand | Überweisungen | Endbestand | Freie Mittel | Bezahlte Rechnungen (in Prüfreihenfolge) |
|---|---|---|---|---|---|---|
| 11.01. | 4.500,00 | 49.000,00 | 33.562,68 | 15.437,32 | 437,32 | R010, R027, R011, R026, R028, R013 |
| 15.01. | 33.300,00 | 48.737,32 | 32.921,34 | 15.815,98 | 815,98 | R012, R029, R030, R014, R015, R022 |
| 18.01. | 17.100,00 | 32.915,98 | 17.391,60 | 15.524,38 | 524,38 | R005, R016, R004 |
| 22.01. | 16.400,00 | 31.924,38 | 16.744,88 | 15.179,50 | 179,50 | R017, R001, R018 |

| Kennzahl | Wert |
|---|---|
| Summe der Überweisungen | 100.620,50 € |
| Niedrigster Stand | 15.179,50 € |
| Genutztes Skonto | 234,15 € (R004, R018) |
| Verlorenes Skonto | 1.393,83 € |
| Pünktlich / später bezahlt | 7 / 11 |
| Offene Posten | 12 Rechnungen, 46.544,25 € |
| davon geschäftskritisch | 5 Rechnungen, 26.372,18 € |
| davon fällig bis 22.01. | 2 Rechnungen, 7.500,02 € |

Kontrolle nach FR-62: 100.620,50 + 234,15 + 46.544,25 = 147.398,90 € (Summe aller Rechnungen).

**Hinweis für den Bericht:** Die geforderten Testfälle brauchen unabhängig hergeleitete Sollwerte. Rechnen Sie die dort verwendeten Werte deshalb selbst von Hand oder in einer Tabelle nach.

---

## 13 Zuordnung der Anforderungen

| Anforderung | Regeln |
|---|---|
| FA01 Geschäftsdaten importieren | FR-01 bis FR-06, FR-10 |
| FA02 Eingaben prüfen | FR-07 bis FR-28, FR-68 |
| FA03 Rahmenbedingungen festlegen | FR-29, FR-30 |
| FA04 Zahlungen planen | FR-31 bis FR-40 |
| FA05 Zahlungen anpassen | FR-41 bis FR-50 |
| FA06 Entscheidungen verstehen | FR-51, FR-52 |
| FA07 Plan bewerten | FR-53 bis FR-62 |
| FA08 Szenarien untersuchen | FR-63 bis FR-68 |
| Übergreifend | FR-69 bis FR-73 |

## Änderungsverlauf

| Version | Datum | Änderung |
|---|---|---|
| 1.0 | 27.12.2026 | Erste Fassung |

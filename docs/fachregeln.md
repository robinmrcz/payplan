# PayPlan – Fachregeln

Diese Übersicht fasst die Vorgaben aus dem [Entwicklungsauftrag](01_PayPlan_Entwicklungsauftrag.pdf) und der [internen Zahlungsrichtlinie](03_PayPlan_Zahlungsrichtlinie.pdf) zusammen. Bei Abweichungen ist die Originalrichtlinie maßgeblich.

## Planungshorizont und Liquidität

- Es gibt vier Zahlläufe am 11., 15., 18. und 22. Januar 2027. Fristen werden in Kalendertagen berechnet; Wochenendfälligkeiten werden nicht verschoben.
- Der Ausgangsbestand vor Eingängen am 11. Januar beträgt 44.500,00 €, die Mindestreserve 15.000,00 €. Beides sind veränderbare Eingaben.
- Am ersten Lauf zählen Eingänge vom 11. Januar. In jedem weiteren Lauf zählen Eingänge nach dem vorherigen Lauf bis einschließlich des aktuellen Laufs. Jeder Eingang zählt genau einmal; spätere Eingänge bleiben unberücksichtigt.
- Für Zahlungen stehen nur Mittel oberhalb der Reserve zur Verfügung. Jede Zahlung gleicht einen Posten vollständig aus. Gesperrte Posten bleiben offen.

## Automatische Priorisierung

Jeder offene Posten erhält bei jedem Lauf genau eine Kategorie. Niedrigere Rangzahl bedeutet höhere Priorität:

| Kategorie | Bedingung | Rang |
| --- | --- | ---: |
| K1 | Überfällig, geschäftskritischer Lieferant | 1 |
| K2 | Überfällig, sonstiger Lieferant | 2 |
| K3 | Unmittelbar fällig, geschäftskritischer Lieferant | 3 |
| K4 | Unmittelbar fällig, sonstiger Lieferant | 4 |
| K5 | Skontofrist läuft unmittelbar aus | 5 |
| K6 | Sonstiger Posten | 6 |

Überfällig bedeutet Fälligkeit vor dem aktuellen Lauf. Unmittelbar fällig bedeutet Fälligkeit ab dem aktuellen Zahltag und vor dem nächsten Lauf. Für den letzten Lauf am 22. Januar gilt der 25. Januar als nächste Grenze. K5 gilt, wenn der Posten frühestens am nächsten Zahltag fällig ist und die Skontofrist am aktuellen Zahltag oder danach, aber vor dem nächsten Lauf endet.

Innerhalb K1 bis K4 gilt die früheste Fälligkeit zuerst. K5 wird nach dem höchsten gerundeten Skontobetrag sortiert. Bei Gleichstand entscheidet die Rechnungs-ID aufsteigend als Zeichenfolge. CSV-Zeilenreihenfolge ist unerheblich. Die Automatik berücksichtigt K1 bis K5, nicht K6.

## Zahlung und Skonto

Skonto gilt einschließlich des letzten Skontotags. Der Rabatt pro Rechnung ist Rechnungsbetrag × Skontosatz, kaufmännisch auf Cent gerundet. Der Zahlbetrag ist Rechnungsbetrag abzüglich dieses Rabatts; ohne gültigen Rabatt gilt der volle Rechnungsbetrag. Eine Rechnung wird automatisch bezahlt, wenn freie Mittel den vollständigen Zahlbetrag decken. Andernfalls bleibt sie offen und der nächste Posten wird geprüft. Pro Lauf wird jeder Posten höchstens einmal berücksichtigt.

## Manuelle Entscheidungen und Szenarien

- Ein Posten kann für den gesamten Zeitraum ausgeschlossen oder für einen der vier Läufe fest vorgemerkt werden. Beides ist aufhebbar.
- Gesperrte oder ausgeschlossene Posten können nicht vorgemerkt werden. Vormerkungen warten bis zum gewählten Lauf und haben dort gemeinsam Vorrang vor der Automatik.
- Reichen die Mittel am vorgemerkten Termin nicht für alle Vormerkungen, ist der Plan ungültig. Termin und Fehlbetrag müssen sichtbar sein.
- Nach jeder Änderung wird vom ursprünglichen Startbestand und den ursprünglichen Rechnungsbeträgen neu gerechnet. Entwürfe belasten Folgeberechnungen nicht zusätzlich.
- Szenarien können Startbestand, Reserve und erwartete Eingänge variieren und müssen zum Ausgangsplan zurückkehren können.

## Kennzahlen und Erklärbarkeit

Je Lauf sollen Eingänge, Anfangsbestand, Überweisungen, Endbestand und freie Mittel nach Reserve ausgewiesen werden. Für jeden Posten und Lauf sollen Kategorie, Entscheidung mit Grund, Überweisung, genutztes Skonto und verbleibender Betrag nachvollziehbar sein.

Über den gesamten Plan sind Summe der Überweisungen, niedrigster Kontostand, genutzte und verlorene Rabatte, fristgerecht beziehungsweise verspätet ausgeglichene Rechnungen sowie offene Posten am Ende auszuweisen. Offene Posten sind zusätzlich nach geschäftskritischen Lieferanten und nach Fälligkeit bis einschließlich 22. Januar aufzuschlüsseln. Ungenutzte Rabatte mit Fristende vom 11. bis einschließlich 22. Januar zählen je Rechnung einmal als Verlust, auch bei einer Zahlsperre.

## Importprüfung

Die Eingabedateien sind `Offene_Posten.csv`, `Lieferantenstamm.csv` und `Zahlungseingaenge.csv` in [`../testdata/`](../testdata/). UTF-8, Semikolon-Trennzeichen, Datumsformat `TT.MM.JJJJ`; Geldbeträge und Prozentsätze als Zahlen mit Dezimalkomma und höchstens zwei Nachkommastellen, ohne Tausendertrennzeichen oder Einheit. `Zahlsperre` und `Geschaeftskritisch` enthalten `JA` oder `NEIN`. Kopfzeilen und Spaltenfolge entsprechen dem Entwicklungsauftrag.

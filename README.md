# PayPlan
https://payplan-blond.vercel.app

Interaktiver Prototyp zur Liquiditäts- und Zahlungsplanung für die Westbogen Maschinenbau GmbH. PayPlan soll vier Zahlläufe vom 11. bis 22. Januar 2027 planen und die Auswirkungen manueller Entscheidungen sowie geänderter Szenarien nachvollziehbar machen.

Die fachliche Grundlage bilden der Entwicklungsauftrag, die E-Mail der Finanzleitung und die interne Zahlungsrichtlinie in [`docs/`](docs/). Die CSV-Dateien aus dem Auftrag liegen unverändert in [`testdata/`](testdata/).

## Projektstruktur

```text
docs/       Originalunterlagen und zusammengefasste Fachregeln
testdata/   Eingabedateien des Ausgangsfalls
src/        Anwendungs- und Planungslogik (im Aufbau)
tests/      Automatisierte Tests (im Aufbau)
```

## Ausgangsfall

- Startbestand vor den Eingängen am 11. Januar: 44.500,00 €
- Mindestreserve: 15.000,00 €
- Zahlläufe: 11., 15., 18. und 22. Januar 2027
- Eingaben: 30 offene Posten, 10 Lieferanten und 8 erwartete Zahlungseingänge

## Fachliche Anforderungen

Die Anwendung soll die drei CSV-Dateien prüfen und einlesen, Lieferanten zuordnen, einen regelbasierten Vorschlag für alle vier Zahlläufe erzeugen und manuelle Vormerkungen oder Ausschlüsse ermöglichen. Sie soll Entscheidungen je Rechnung erklären, Liquiditätskennzahlen zeigen und veränderbare Szenarien unterstützen. Die vollständigen Regeln stehen in [`docs/fachregeln.md`](docs/fachregeln.md).

## Datenformat

CSV-Dateien sind UTF-8-kodiert und verwenden Semikolon als Trennzeichen. Datumswerte stehen im Format `TT.MM.JJJJ`; Geldbeträge und Prozentsätze verwenden Dezimalkommas ohne Tausendertrennzeichen oder Währungssymbol. Die Kopfzeilen und Spaltenreihenfolgen sind in den Dateien vorgegeben.

## Dokumente

- [Entwicklungsauftrag #3](docs/01_PayPlan_Entwicklungsauftrag.pdf)
- [E-Mail der Finanzleitung](docs/02_PayPlan_E-Mail_Finanzleitung.pdf)
- [Interne Zahlungsrichtlinie](docs/03_PayPlan_Zahlungsrichtlinie.pdf)
- [Fachregeln (Zusammenfassung)](docs/fachregeln.md)

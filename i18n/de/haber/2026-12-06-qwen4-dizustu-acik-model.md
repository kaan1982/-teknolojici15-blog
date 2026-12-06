---
title: "Alibaba veröffentlicht das erste offene Qwen4-Modell: 1 Million Token auf dem Laptop"
excerpt: "Qwen4-35B-A3B nutzt pro Schritt nur 3 Milliarden Parameter; das Modell versteht Bilder und Videos und läuft auf einem Laptop mit 24 GB Speicher."
hook: "Großes Modell, kleiner Rechner"
fact: "3 Mrd."
factLabel: "Aktive Parameter pro Token"
category: "News"
---
Alibaba hat am 4. Dezember mit Qwen4-35B-A3B das erste Modell mit offenen Gewichten aus der Qwen4-Familie auf Hugging Face und ModelScope veröffentlicht. Das Modell steht unter der Apache-2.0-Lizenz und darf damit auch kommerziell kostenlos genutzt werden. Die Qwen4-Familie war Mitte November mit dem geschlossenen Qwen4-Max vorgestellt worden.

## Wenige Parameter, langes Gedächtnis

Das Modell nutzt eine "Mixture of Experts"-Architektur (MoE): Es hat rund 35 Milliarden Parameter, doch pro Token sind nur etwa 3 Milliarden davon aktiv. In jedem Schritt werden 8 von 256 Experten sowie ein gemeinsamer Experte zugeschaltet. Das Kontextfenster reicht bis zu 1 Million Token, das Modell kann also lange Dokumente oder Videos in einem Durchgang lesen. Neben Text versteht es auch Bild- und Videoeingaben direkt.

Die Architektur ist hybrid: Einige Schichten verdichten den Verlauf in einen Speicher fester Größe, während Schichten mit spärlicher Aufmerksamkeit (sparse attention) die Details bewahren. Ein zusätzlicher Baustein, der mehrere Token im Voraus vorhersagt, beschleunigt die Antworten.

## Auf einem gewöhnlichen Laptop

Laut VentureBeat benötigen die komprimierten Versionen etwa 18 bis 25 GB Speicher und passen damit auf einen Laptop mit 24 GB Speicher. Im unabhängigen Index von Artificial Analysis erreicht das Modell 25 Punkte, rund 5 Punkte vor offenen Modellen ähnlicher Größe, aber deutlich hinter den besten geschlossenen Modellen. Schwächen gibt es auch: Es produziert sehr lange Antworten und schneidet bei Tests zum Faktenwissen schwach ab.

## Warum das wichtig ist

Leistungsstarke KI-Modelle zu betreiben, erfordert meist teure Cloud-Server. Modelle wie Qwen4-35B-A3B öffnen allen die lokale Nutzung, bei der die Daten den Rechner nie verlassen, und erhöhen den Preisdruck. Wie knapp Computerspeicher einmal war, haben wir in [unserem Artikel über Apollo 11](/yazi/apollo-11-bilgisayari-4-kb-bellek/) erzählt.

---
title: "Amazon stellt mit Ergo sein erstes Open-Weight-Modell vor, dazu Trainium3SR als Beschleuniger"
excerpt: "Ergo mit 1,1 Billionen Parametern ist ein Programmiermodell, das jeder herunterladen und kommerziell nutzen kann; mit dem neuen Chipsystem erzeugt es 2.200 Token pro Sekunde."
hook: "Amazon öffnet die Tür"
fact: "1,1 Billionen"
factLabel: "Parameter von Ergo insgesamt"
category: "News"
---
Auf seiner Konferenz re:Invent in Las Vegas hat Amazon eine Ankündigung gemacht, die seine Strategie verändert: Ergo, das erste KI-Modell des Unternehmens mit offenen Gewichten. Das Modell lässt sich bei Hugging Face herunterladen; man darf es auf eigenen Servern betreiben, feinabstimmen, verändern und in kommerziellen Produkten einsetzen. Einzige Bedingung ist die Einhaltung von Amazons Richtlinie zur zulässigen Nutzung.

## Gebaut für Coding-Agenten

Ergo hat mit seiner Mixture-of-Experts-Architektur insgesamt 1,1 Billionen Parameter, von denen pro Token jedoch nur 55 Milliarden aktiv werden. Es kann einen Kontext von 1 Million Token lesen und in einer einzigen Antwort bis zu 128.000 Token schreiben. Laut Amazon liegt das Modell in allen sieben veröffentlichten Programmiertests unter den offenen Modellen aus den USA auf Platz eins. Es übertrifft die geschlossenen Modelle der vorherigen Generation von OpenAI und Anthropic, bleibt aber hinter deren neuesten zurück. Diese Vergleiche beruhen auf Messungen des Unternehmens selbst.

## Die eigentliche Überraschung ist der Chip

Zusammen mit dem Modell stellte Amazon ein System namens Trainium3SR vor. Dabei liest der Chip Trainium3 den Prompt, während neue Chips, die das Modell im SRAM-Speicher halten, die Antwort erzeugen. Allein auf Trainium3 erzeugt Ergo mehr als 400 Token pro Sekunde, auf diesem System bis zu 2.200 Token. Amazon nennt diese Version "Ergo Turbo". Bei Bedrock kostet eine Million Eingabetoken 1 Dollar, eine Million Ausgabetoken 3 Dollar. Trainium3SR befindet sich vorerst in einer begrenzten Vorschau.

Amazons Senior Vice President Peter DeSantis sagte, dass die meisten der besten offenen Modelle von einigen wenigen Unternehmen in China stammen, mache Kunden in Bezug auf Lieferkontinuität, Sicherheit und Regulierung nervös. In der Computergeschichte reichen die Wurzeln der gemeinsamen Entwicklung von Hardware und Software bis zum [ersten Mikroprozessor, dem Intel 4004](/yazi/intel-4004-ilk-mikroislemci/), zurück.

## Warum ist das wichtig?

An der Spitze der offenen Modelle standen lange chinesische Labore wie Moonshot AI und DeepSeek. Amazons ehrgeiziger Einstieg in dieses Feld heizt den Wettbewerb um offene Modelle in den USA an. Dass Modell und Chip gemeinsam entwickelt werden, ist zudem ein Schachzug gegen Nvidia im Kampf um Geschwindigkeit und Kosten.

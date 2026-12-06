---
title: "Alibaba brengt eerste open Qwen4-model uit: 1 miljoen tokens op een laptop"
excerpt: "Qwen4-35B-A3B gebruikt per stap maar 3 miljard parameters; het model begrijpt beeld en video en kan draaien op een laptop met 24 GB geheugen."
hook: "Groot model, kleine computer"
fact: "3 miljard"
factLabel: "Actieve parameters per token"
category: "Nieuws"
---
Alibaba heeft op 4 december Qwen4-35B-A3B, het eerste model met open gewichten uit de Qwen4-familie, uitgebracht op Hugging Face en ModelScope. Het model valt onder de Apache 2.0-licentie en mag dus ook commercieel gratis worden gebruikt. De Qwen4-familie werd half november voorgesteld met het gesloten Qwen4-Max.

## Weinig parameters, lang geheugen

Het model gebruikt een "mixture of experts"-architectuur (MoE): het heeft ongeveer 35 miljard parameters, maar per token zijn er maar zo'n 3 miljard actief. Van de 256 experts worden er per stap 8 ingeschakeld, plus een gedeelde expert. Het contextvenster loopt op tot 1 miljoen tokens, wat betekent dat het lange documenten of video's in één keer kan lezen. Naast tekst begrijpt het ook beeld- en video-invoer direct.

De architectuur is hybride: sommige lagen comprimeren de geschiedenis tot een geheugen van vaste grootte, terwijl lagen met spaarzame aandacht de details bewaren. Een extra onderdeel dat een paar tokens vooruit voorspelt, maakt de antwoorden bovendien sneller.

## Op een gewone laptop

Volgens VentureBeat vragen de gecomprimeerde versies ongeveer 18 tot 25 GB geheugen, wat betekent dat ze passen op een laptop met 24 GB geheugen. In de onafhankelijke index van Artificial Analysis haalt het model 25 punten, ongeveer 5 punten meer dan open modellen van vergelijkbare grootte, maar ruim achter de beste gesloten modellen. Er zijn ook zwakke punten: het geeft erg lange antwoorden en scoort laag in tests op kennisherinnering.

## Waarom is dit belangrijk?

Krachtige AI-modellen draaien vraagt meestal om dure cloudservers. Modellen als Qwen4-35B-A3B maken lokaal gebruik, waarbij de gegevens de computer nooit verlaten, voor iedereen mogelijk en verhogen de prijsdruk. Hoe schaars computergeheugen ooit was, vertelden we in ons [artikel over Apollo 11](/yazi/apollo-11-bilgisayari-4-kb-bellek/).

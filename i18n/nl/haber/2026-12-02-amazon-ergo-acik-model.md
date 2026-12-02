---
title: "Amazon presenteert Ergo, zijn eerste open-gewichtenmodel, en Trainium3SR dat het versnelt"
excerpt: "Ergo, met 1,1 biljoen parameters, is een programmeermodel dat iedereen kan downloaden en commercieel kan gebruiken; met het nieuwe chipsysteem haalt het tot 2.200 tokens per seconde."
hook: "Amazon zet de deur open"
fact: "1,1 biljoen"
factLabel: "Totaal aantal parameters van Ergo"
category: "Nieuws"
---
Op de re:Invent-conferentie in Las Vegas deed Amazon een aankondiging die zijn strategie verandert: Ergo, het eerste AI-model met open gewichten van het bedrijf. Het model is te downloaden via Hugging Face; je mag het op je eigen servers draaien, finetunen, aanpassen en in commerciële producten gebruiken. De enige voorwaarde is dat je je houdt aan het beleid voor acceptabel gebruik van Amazon.

## Ontworpen voor programmeeragents

Ergo heeft dankzij een mixture-of-experts-architectuur in totaal 1,1 biljoen parameters, maar per token worden er slechts 55 miljard daarvan ingezet. Het kan een context van 1 miljoen tokens lezen en tot 128.000 tokens schrijven in één antwoord. Volgens Amazon staat het model op de eerste plaats onder de Amerikaanse open modellen in alle zeven programmeertests die het bekendmaakte. Het verslaat de gesloten modellen van de vorige generatie van OpenAI en Anthropic, maar blijft achter bij de nieuwste. Die vergelijkingen zijn metingen van het bedrijf zelf.

## De echte verrassing zit in de chip

Samen met het model presenteerde Amazon ook een systeem met de naam Trainium3SR. Daarin leest de Trainium3-chip de prompt, terwijl nieuwe chips die het model in SRAM-geheugen bewaren het antwoord genereren. Op Trainium3 alleen produceert Ergo meer dan 400 tokens per seconde, in dit systeem loopt dat op tot 2.200 tokens. Amazon noemt deze versie "Ergo Turbo". Op Bedrock kost het 1 dollar per miljoen inputtokens en 3 dollar per miljoen outputtokens. Trainium3SR is voorlopig in beperkte preview.

Peter DeSantis, senior vicepresident bij Amazon, zei dat het feit dat de meeste topmodellen met open gewichten van een paar Chinese bedrijven komen, klanten ongerust maakt over leveringszekerheid, beveiliging en regelgeving. In de computergeschiedenis gaat het samen ontwerpen van hardware en software terug tot [de eerste microprocessor, de Intel 4004](/yazi/intel-4004-ilk-mikroislemci/).

## Waarom is dit belangrijk?

Aan de top van de open modellen stonden lange tijd Chinese labs zoals Moonshot AI en DeepSeek. Dat Amazon dit terrein ambitieus betreedt, zet de concurrentie rond open modellen in de VS op scherp. Dat het model en chip samen ontwerpt, is bovendien een zet tegen Nvidia in de strijd om snelheid en kosten.

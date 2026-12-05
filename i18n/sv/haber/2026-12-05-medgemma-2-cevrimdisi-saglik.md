---
title: "Googles öppna vårdmodell fungerar utan internet: MedGemma 2"
excerpt: "MedGemma 2, byggd på Gemma 4, kan söka i patientjournaler och räkna ut kliniska poäng; den lilla versionen körs helt offline i telefonen."
hook: "I läkarens ficka, utan internet"
fact: "10 milj.+"
factLabel: "Nedladdningar av första MedGemma"
category: "Nyheter"
---
Google släppte den 3 december MedGemma 2, en öppen AI-modell särskilt för vården. Modellen är byggd på Gemma 4 och utformad för att utvecklare ska kunna skapa kliniska verktyg som används under en läkares tillsyn. Enligt Google har den första MedGemma laddats ner mer än 10 miljoner gånger sedan lanseringen 2025, och över 1 000 härledda modeller har skapats.

## Två storlekar: server och ficka

MedGemma 2 kommer i två versioner. Versionen 26B är en "mixture of experts"-modell; eftersom bara 4 miljarder parametrar arbetar vid varje fråga är den snabb och billig på en server eller en lokal dator. Versionen E4B är däremot så liten att den kan köras helt utan internet på telefon, surfplatta och bärbar dator. På så sätt kan patientdata användas utan att lämna enheten.

## Vad kan den göra?

Modellen kan upptäcka information som saknas och anropa rätt verktyg. Google nämner som exempel: att söka i elektroniska patientjournaler enligt FHIR-standarden, att skriva kod som räknar ut kliniska poäng ur riktlinjer och att svara med citat från PubMed eller sjukhusets egna rutiner. Enligt tabellen som The Decoder återger höjer den lilla versionen träffsäkerheten i ett test av kliniska beräkningar från 37,9 procent för Gemma 4 E4B till 59,1 procent.

Det finns ändå begränsningar. The Decoder noterar att till och med vissa äldre ledande modeller slår MedGemma 2 i en del medicinska tester. Modellen är gratis på plattformar som Hugging Face och Ollama, men utvecklarna måste själva skaffa myndigheternas godkännanden och ta ansvar för resultaten. Jacaranda Health i Tanzania och AIIMS i Indien använder redan den tidigare versionen för lokala verktyg.

## Varför är det viktigt?

Två av vårdens största hinder är patienternas integritet och svag internetuppkoppling. En öppen modell som körs offline i telefonen kan låta kliniker på landsbygden använda AI utan att skicka data till molnet. Hur mobiltelefonen kom till berättade vi i vår [artikel om det första mobilsamtalet](/yazi/ilk-cep-telefonu-gorusmesi-1973/).

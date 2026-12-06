---
title: "Alibaba släpper första öppna Qwen4-modellen: 1 miljon token på en bärbar dator"
excerpt: "Qwen4-35B-A3B använder bara 3 miljarder parametrar per steg; modellen förstår bild och video och kan köras på en bärbar dator med 24 GB minne."
hook: "Stor modell, liten dator"
fact: "3 miljarder"
factLabel: "Aktiva parametrar per token"
category: "Nyheter"
---
Alibaba släppte den 4 december Qwen4-35B-A3B, den första modellen med öppna vikter i Qwen4-familjen, på Hugging Face och ModelScope. Modellen kommer med Apache 2.0-licens och får alltså användas gratis även kommersiellt. Qwen4-familjen presenterades i mitten av november med den stängda Qwen4-Max.

## Få parametrar, långt minne

Modellen bygger på en "mixture of experts"-arkitektur (MoE): den har omkring 35 miljarder parametrar, men för varje token arbetar bara runt 3 miljarder. Av 256 experter kopplas 8 in i varje steg, plus en gemensam expert. Kontextfönstret räcker upp till 1 miljon token, vilket betyder att den kan läsa långa dokument eller videor i ett svep. Förutom text förstår den även bild- och videoindata direkt.

Arkitekturen är hybrid: vissa lager komprimerar historiken till ett minne med fast storlek, medan glesa uppmärksamhetslager bevarar detaljerna. En extra del som förutser några token i förväg gör dessutom svaren snabbare.

## På en vanlig bärbar dator

Enligt VentureBeat kräver de komprimerade versionerna ungefär 18 till 25 GB minne, vilket betyder att de ryms på en bärbar dator med 24 GB minne. I det oberoende Artificial Analysis-indexet får modellen 25 poäng, omkring 5 poäng före öppna modeller i liknande storlek, men en bra bit efter de bästa stängda modellerna. Den har också svagheter: den ger mycket långa svar och presterar svagt i tester av faktaminne.

## Varför är det viktigt?

Att köra kraftfulla AI-modeller kräver oftast dyra molnservrar. Modeller som Qwen4-35B-A3B öppnar för lokal användning där data aldrig lämnar datorn, för alla, och ökar prispressen. Hur ont om datorminne det en gång var berättade vi i vår [artikel om Apollo 11](/yazi/apollo-11-bilgisayari-4-kb-bellek/).

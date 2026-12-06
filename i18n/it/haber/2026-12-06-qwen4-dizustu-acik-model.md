---
title: "Alibaba pubblica il primo modello aperto di Qwen4: 1 milione di token su un portatile"
excerpt: "Qwen4-35B-A3B usa solo 3 miliardi di parametri a ogni passaggio; il modello, che comprende immagini e video, può girare su un portatile con 24 GB di memoria."
hook: "Grande modello, piccolo computer"
fact: "3 miliardi"
factLabel: "Parametri attivi per ogni token"
category: "Notizie"
---
Il 4 dicembre Alibaba ha pubblicato su Hugging Face e ModelScope Qwen4-35B-A3B, il primo modello a pesi aperti della famiglia Qwen4. Il modello è rilasciato con licenza Apache 2.0, quindi può essere usato gratuitamente anche a fini commerciali. La famiglia Qwen4 era stata presentata a metà novembre con il modello chiuso Qwen4-Max.

## Pochi parametri, memoria lunga

Il modello usa un'architettura "mixture of experts" (MoE): ha circa 35 miliardi di parametri, ma per ogni token ne lavorano solo circa 3 miliardi. A ogni passaggio, su 256 esperti se ne attivano 8 più un esperto condiviso. La finestra di contesto arriva fino a 1 milione di token, il che significa poter leggere in una sola volta documenti o video lunghi. Oltre al testo, comprende direttamente anche immagini e video in ingresso.

L'architettura è ibrida: alcuni strati comprimono la cronologia in una memoria di dimensione fissa, mentre strati di attenzione sparsa conservano i dettagli. Un componente aggiuntivo che prevede in anticipo alcuni token rende inoltre più veloci le risposte.

## Su un normale portatile

Secondo VentureBeat, le versioni compresse richiedono tra circa 18 e 25 GB di memoria, il che significa che entrano in un portatile con 24 GB di memoria. Nell'indice indipendente di Artificial Analysis il modello ottiene 25 punti, circa 5 punti più dei modelli aperti di dimensioni simili, ma resta parecchio indietro rispetto ai migliori modelli chiusi. Ha anche dei punti deboli: produce risposte molto lunghe e ottiene risultati bassi nei test di richiamo delle conoscenze.

## Perché è importante?

Far girare modelli di IA potenti richiede spesso costosi server cloud. Modelli come Qwen4-35B-A3B aprono a tutti l'uso in locale, in cui i dati non lasciano mai il computer, e aumentano la pressione sui prezzi. Quanto fosse scarsa un tempo la memoria dei computer lo abbiamo raccontato nel nostro [articolo sull'Apollo 11](/yazi/apollo-11-bilgisayari-4-kb-bellek/).

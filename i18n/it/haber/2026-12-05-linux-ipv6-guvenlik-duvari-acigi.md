---
title: "Falla critica di 21 anni nel kernel Linux: i pacchetti IPv6 aggirano il firewall"
excerpt: "Un errore di overflow presente nel kernel dal 2006 permette a frammenti IPv6 appositamente costruiti di aggirare le regole del firewall; le patch sono già disponibili."
hook: "Il firewall guarda la porta sbagliata"
fact: "21 anni"
factLabel: "Da quanto la falla era nel kernel"
category: "Notizie"
---
Una falla critica rimasta nel kernel Linux per circa 21 anni permette ad aggressori remoti di aggirare le regole del firewall con pacchetti IPv6 appositamente costruiti. La vulnerabilità, tracciata come CVE-2026-139281, è stata resa pubblica il 3 dicembre. Red Hat l'ha classificata come "critica" assegnandole un punteggio di 9,1 su 10.

## Dov'è l'errore?

Il problema si trova nella parte di tracciamento delle connessioni (conntrack) di Netfilter, il sistema su cui si basano i firewall di Linux. Una funzione arrivata con la versione 2.6.15, pubblicata nel gennaio 2006, quando riassembla i pacchetti IPv6 frammentati conserva un'informazione di posizione in una variabile di soli 8 bit. Quando la catena di intestazioni di estensione del pacchetto supera i 255 byte, quel numero va in overflow, ricomincia da capo e punta al byte sbagliato.

Il risultato è che firewall e kernel vedono cose diverse. Nell'esempio degli sviluppatori del kernel, conntrack crede che il traffico sia diretto alla porta UDP 53 usata dal DNS, mentre i dati raggiungono un servizio in ascolto su UDP 9999. L'aggressore non ha bisogno né di password né di interazione dell'utente.

## Chi l'ha scoperta e cosa fare?

La falla è stata scoperta da Jérémy Jean dell'ANSSI, l'agenzia francese per la sicurezza informatica. La correzione è una piccola patch che trasforma la variabile da 8 bit in un intero. Le versioni del kernel corrette sono 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65 e 7.3.6. Debian 12 e 13 sono tra i sistemi colpiti; Canonical invece ha attribuito alla falla una gravità media, con un punteggio di 6,9. In attesa della patch, Red Hat consiglia di disattivare IPv6 sui sistemi che non ne hanno bisogno.

## Perché è importante?

Linux gira sulla maggior parte di server, cloud e modem domestici. Il fatto che un numero che non sta in un solo byte sia passato inosservato per due decenni mostra per quanto tempo il codice vecchio possa portarsi dietro dei rischi. Cosa succede quando i numeri non ci stanno lo abbiamo raccontato nel nostro [articolo sul problema del 2038](/yazi/2038-problemi/).

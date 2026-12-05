---
title: "Da Google un modello sanitario aperto che funziona senza internet: MedGemma 2"
excerpt: "Basato su Gemma 4, MedGemma 2 sa interrogare le cartelle cliniche e calcolare punteggi clinici; la versione piccola funziona su smartphone completamente offline."
hook: "In tasca al medico, senza internet"
fact: "10 mln+"
factLabel: "Download del primo MedGemma"
category: "Notizie"
---
Il 3 dicembre Google ha pubblicato MedGemma 2, un modello di intelligenza artificiale aperto dedicato alla sanità. Costruito su Gemma 4, il modello è pensato per permettere agli sviluppatori di creare strumenti clinici da usare sotto la supervisione di un medico. Secondo Google, il primo MedGemma è stato scaricato più di 10 milioni di volte dal suo lancio nel 2025 e ne sono nati oltre 1.000 modelli derivati.

## Due taglie: server e tasca

MedGemma 2 arriva in due versioni. La versione 26B è un modello "mixture of experts": poiché a ogni richiesta lavorano solo 4 miliardi di parametri, è veloce ed economica su un server o su un computer locale. La versione E4B è invece abbastanza piccola da funzionare completamente senza internet su telefono, tablet e portatile. Così i dati dei pazienti possono essere usati senza mai lasciare il dispositivo.

## Cosa sa fare?

Il modello è in grado di accorgersi delle informazioni mancanti e di richiamare lo strumento giusto. Gli esempi citati da Google sono: interrogare cartelle cliniche elettroniche nello standard FHIR, generare codice che calcola i punteggi clinici previsti dalle linee guida e rispondere citando PubMed o i protocolli interni dell'ospedale. Secondo la tabella riportata da The Decoder, nel test di calcolo clinico la versione piccola porta l'accuratezza dal 37,9% di Gemma 4 E4B al 59,1%.

Ci sono comunque dei limiti. The Decoder nota che persino alcuni modelli di frontiera più vecchi superano MedGemma 2 in certi test medici. Il modello è gratuito su piattaforme come Hugging Face e Ollama, ma gli sviluppatori devono ottenere da soli le approvazioni normative e assumersi la responsabilità dei risultati. In Tanzania Jacaranda Health e in India l'AIIMS usano già la versione precedente per strumenti locali.

## Perché è importante?

Nella sanità due degli ostacoli più grandi sono la riservatezza dei pazienti e una connessione internet debole. Un modello aperto che funziona offline su telefono può permettere alle cliniche rurali di usare l'IA senza inviare dati al cloud. Come è nato il telefono cellulare lo abbiamo raccontato nel nostro [articolo sulla prima telefonata da cellulare](/yazi/ilk-cep-telefonu-gorusmesi-1973/).

---
title: "Google's open health model that works without internet: MedGemma 2"
excerpt: "Built on Gemma 4, MedGemma 2 can query patient records and calculate clinical scores; its small version runs fully offline on a phone."
hook: "In the doctor's pocket, offline"
fact: "10M+"
factLabel: "Downloads of the first MedGemma"
category: "News"
---
On December 3, Google released MedGemma 2, an open AI model built specifically for healthcare. Built on Gemma 4, the model is designed to help developers create clinical tools that are used under physician supervision. According to Google, the first MedGemma has been downloaded more than 10 million times since its launch in 2025, and over 1,000 derivative models have been built from it.

## Two sizes: server and pocket

MedGemma 2 comes in two versions. The 26B version is a "mixture of experts" model; because only 4 billion parameters are active for each query, it is fast and cheap on a server or a local computer. The E4B version is small enough to run completely offline on phones, tablets and laptops. This means patient data can be used without ever leaving the device.

## What can it do?

The model can notice missing information and call the right tool. Google lists examples such as querying electronic health records in the FHIR standard, generating code that calculates clinical scores from guidelines, and answering with citations from PubMed or the hospital's own protocols. According to a table reported by The Decoder, the small version raises accuracy on a clinical calculation test from Gemma 4 E4B's 37.9 percent to 59.1 percent.

There are still limits. The Decoder notes that even some older frontier models beat MedGemma 2 on certain medical tests. The model is free on platforms such as Hugging Face and Ollama, but developers must obtain regulatory approvals themselves and take responsibility for its outputs. Jacaranda Health in Tanzania and AIIMS in India already use the previous version for local tools.

## Why it matters

Patient privacy and weak internet connections are among the biggest obstacles in healthcare. An open model that runs offline on a phone could let rural clinics use AI without sending data to the cloud. We told how the mobile phone was born in [our article on the first mobile phone call](/yazi/ilk-cep-telefonu-gorusmesi-1973/).

---
title: "Googles offenes Gesundheitsmodell, das ohne Internet läuft: MedGemma 2"
excerpt: "Das auf Gemma 4 basierende MedGemma 2 kann Patientenakten abfragen und klinische Scores berechnen; die kleine Version läuft komplett offline auf dem Handy."
hook: "In der Arzttasche, ganz offline"
fact: "10 Mio.+"
factLabel: "Downloads des ersten MedGemma"
category: "News"
---
Google hat am 3. Dezember MedGemma 2 veröffentlicht, ein offenes KI-Modell speziell für das Gesundheitswesen. Das auf Gemma 4 aufbauende Modell soll Entwicklern helfen, klinische Werkzeuge zu bauen, die unter ärztlicher Aufsicht eingesetzt werden. Laut Google wurde das erste MedGemma seit seinem Start 2025 mehr als 10 Millionen Mal heruntergeladen, und es sind über 1.000 abgeleitete Modelle entstanden.

## Zwei Größen: Server und Hosentasche

MedGemma 2 kommt in zwei Versionen. Die 26B-Version ist ein "Mixture of Experts"-Modell; da pro Anfrage nur 4 Milliarden Parameter aktiv sind, ist sie auf einem Server oder lokalen Rechner schnell und günstig. Die E4B-Version ist klein genug, um auf Smartphones, Tablets und Laptops vollständig ohne Internet zu laufen. So lassen sich Patientendaten nutzen, ohne dass sie das Gerät verlassen.

## Was kann es?

Das Modell erkennt fehlende Informationen und kann das passende Werkzeug aufrufen. Google nennt als Beispiele: elektronische Gesundheitsakten im FHIR-Standard abfragen, Code erzeugen, der klinische Scores aus Leitlinien berechnet, und Antworten mit Zitaten aus PubMed oder den eigenen Protokollen des Krankenhauses geben. Laut einer von The Decoder wiedergegebenen Tabelle steigert die kleine Version die Genauigkeit in einem Test zu klinischen Berechnungen von 37,9 Prozent bei Gemma 4 E4B auf 59,1 Prozent.

Grenzen gibt es dennoch. The Decoder merkt an, dass selbst einige ältere Spitzenmodelle MedGemma 2 in manchen medizinischen Tests übertreffen. Das Modell ist auf Plattformen wie Hugging Face und Ollama kostenlos erhältlich; Entwickler müssen jedoch behördliche Zulassungen selbst einholen und die Verantwortung für die Ergebnisse übernehmen. Jacaranda Health in Tansania und AIIMS in Indien nutzen die Vorgängerversion bereits für lokale Werkzeuge.

## Warum das wichtig ist

Zu den größten Hürden im Gesundheitswesen gehören der Schutz der Patientendaten und schwaches Internet. Ein offenes Modell, das offline auf dem Handy läuft, könnte ländlichen Kliniken KI ermöglichen, ohne Daten in die Cloud zu schicken. Wie das Mobiltelefon entstand, haben wir in [unserem Artikel über das erste Handygespräch](/yazi/ilk-cep-telefonu-gorusmesi-1973/) erzählt.

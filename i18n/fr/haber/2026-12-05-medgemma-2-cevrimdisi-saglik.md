---
title: "Le modèle de santé ouvert de Google qui fonctionne sans Internet : MedGemma 2"
excerpt: "Basé sur Gemma 4, MedGemma 2 peut interroger des dossiers patients et calculer des scores cliniques ; sa petite version fonctionne entièrement hors ligne sur un téléphone."
hook: "Dans la poche du médecin, hors ligne"
fact: "10 M+"
factLabel: "Téléchargements du premier MedGemma"
category: "Actualité"
---
Le 3 décembre, Google a publié MedGemma 2, un modèle d'IA ouvert conçu spécialement pour la santé. Construit sur Gemma 4, le modèle doit permettre aux développeurs de créer des outils cliniques utilisés sous la supervision d'un médecin. Selon Google, le premier MedGemma a été téléchargé plus de 10 millions de fois depuis son lancement en 2025, et plus de 1 000 modèles dérivés en ont été tirés.

## Deux tailles : serveur et poche

MedGemma 2 se décline en deux versions. La version 26B est un modèle à "mélange d'experts" ; comme seuls 4 milliards de paramètres sont actifs à chaque requête, elle est rapide et peu coûteuse sur un serveur ou un ordinateur local. La version E4B est assez petite pour fonctionner entièrement sans Internet sur un téléphone, une tablette ou un ordinateur portable. Les données des patients peuvent ainsi être exploitées sans jamais quitter l'appareil.

## Que sait-il faire ?

Le modèle sait repérer une information manquante et appeler le bon outil. Google cite comme exemples l'interrogation de dossiers de santé électroniques au standard FHIR, la génération de code calculant des scores cliniques issus des recommandations, et des réponses appuyées sur des citations de PubMed ou des protocoles propres à l'hôpital. Selon un tableau relayé par The Decoder, la petite version fait passer la précision sur un test de calcul clinique de 37,9 % pour Gemma 4 E4B à 59,1 %.

Il y a toutefois des limites. The Decoder note que même certains modèles de pointe plus anciens devancent MedGemma 2 sur certains tests médicaux. Le modèle est gratuit sur des plateformes comme Hugging Face et Ollama, mais les développeurs doivent obtenir eux-mêmes les autorisations réglementaires et assumer la responsabilité des résultats. Jacaranda Health en Tanzanie et l'AIIMS en Inde utilisent déjà la version précédente pour des outils locaux.

## Pourquoi c'est important

La confidentialité des patients et la faiblesse des connexions Internet comptent parmi les plus grands obstacles dans la santé. Un modèle ouvert qui fonctionne hors ligne sur un téléphone pourrait permettre aux cliniques rurales d'utiliser l'IA sans envoyer de données vers le cloud. Nous avions raconté la naissance du téléphone portable dans [notre article sur le premier appel depuis un portable](/yazi/ilk-cep-telefonu-gorusmesi-1973/).

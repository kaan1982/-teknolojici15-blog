---
title: "Alibaba publie le premier modèle ouvert Qwen4 : 1 million de tokens sur un portable"
excerpt: "Qwen4-35B-A3B n'utilise que 3 milliards de paramètres à chaque étape ; capable de comprendre images et vidéos, le modèle tourne sur un portable doté de 24 Go de mémoire."
hook: "Grand modèle, petit ordinateur"
fact: "3 milliards"
factLabel: "Paramètres actifs par token"
category: "Actualité"
---
Le 4 décembre, Alibaba a publié sur Hugging Face et ModelScope Qwen4-35B-A3B, le premier modèle à poids ouverts de la famille Qwen4. Le modèle est distribué sous licence Apache 2.0 : il peut donc être utilisé gratuitement, y compris à des fins commerciales. La famille Qwen4 avait été présentée à la mi-novembre avec le modèle fermé Qwen4-Max.

## Peu de paramètres, une longue mémoire

Le modèle repose sur une architecture de "mélange d'experts" (MoE) : il compte environ 35 milliards de paramètres, mais seuls 3 milliards environ sont actifs pour chaque token. À chaque étape, 8 experts sur 256 ainsi qu'un expert partagé entrent en jeu. La fenêtre de contexte atteint 1 million de tokens, ce qui lui permet de lire de longs documents ou des vidéos en une seule fois. En plus du texte, il comprend directement les images et les vidéos.

L'architecture est hybride : certaines couches compressent l'historique dans une mémoire de taille fixe, tandis que des couches d'attention clairsemée préservent les détails. Un composant supplémentaire, qui prédit plusieurs tokens à l'avance, accélère aussi les réponses.

## Sur un portable ordinaire

Selon VentureBeat, les versions compressées demandent environ 18 à 25 Go de mémoire, ce qui leur permet de tenir sur un portable doté de 24 Go. Avec 25 points sur l'indice indépendant d'Artificial Analysis, le modèle devance d'environ 5 points les modèles ouverts de taille similaire, mais reste nettement derrière les meilleurs modèles fermés. Il a aussi des points faibles : il produit des réponses très longues et obtient de faibles scores aux tests de connaissances.

## Pourquoi c'est important

Faire tourner des modèles d'IA puissants exige le plus souvent de coûteux serveurs dans le cloud. Des modèles comme Qwen4-35B-A3B ouvrent à tous un usage local, où les données ne quittent jamais l'ordinateur, et accentuent la pression sur les prix. Nous avons raconté à quel point la mémoire informatique était autrefois rare dans [notre article sur Apollo 11](/yazi/apollo-11-bilgisayari-4-kb-bellek/).

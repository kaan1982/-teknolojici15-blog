---
title: "Amazon présente Ergo, son premier modèle à poids ouverts, et Trainium3SR pour l'accélérer"
excerpt: "Avec 1,1 billion de paramètres, Ergo est un modèle de programmation que chacun peut télécharger et utiliser commercialement ; avec le nouveau système de puces, il génère 2 200 tokens par seconde."
hook: "Amazon ouvre la porte"
fact: "1,1 billion"
factLabel: "Nombre total de paramètres d'Ergo"
category: "Actualité"
---
Lors de sa conférence re:Invent à Las Vegas, Amazon a fait une annonce qui change sa stratégie : Ergo, le premier modèle d'IA à poids ouverts de l'entreprise. Le modèle peut être téléchargé sur Hugging Face ; on est libre de le faire tourner sur ses propres serveurs, de l'affiner, de le modifier et de l'utiliser dans des produits commerciaux. Seule condition : respecter la politique d'utilisation acceptable d'Amazon.

## Conçu pour les agents de programmation

Grâce à son architecture de mélange d'experts (mixture of experts), Ergo compte 1,1 billion de paramètres au total, mais seuls 55 milliards d'entre eux sont activés pour chaque token. Il peut lire un contexte de 1 million de tokens et écrire jusqu'à 128 000 tokens en une seule réponse. Selon Amazon, le modèle arrive premier parmi les modèles ouverts américains sur les sept tests de programmation qu'il a publiés. Il dépasse les modèles fermés de la génération précédente d'OpenAI et d'Anthropic, mais reste derrière leurs modèles les plus récents. Ces comparaisons sont les propres mesures de l'entreprise.

## La vraie surprise, c'est la puce

Avec le modèle, Amazon a aussi présenté un système baptisé Trainium3SR. La puce Trainium3 y lit la requête, tandis que de nouvelles puces qui gardent le modèle en mémoire SRAM produisent la réponse. Seul sur Trainium3, Ergo génère plus de 400 tokens par seconde ; sur ce système, il monte jusqu'à 2 200 tokens. Amazon appelle cette version "Ergo Turbo". Sur Bedrock, le prix est de 1 dollar par million de tokens en entrée et de 3 dollars par million de tokens en sortie. Trainium3SR est pour l'instant en préversion limitée.

Peter DeSantis, vice-président senior d'Amazon, a expliqué que le fait que la plupart des meilleurs modèles ouverts viennent d'une poignée d'entreprises chinoises inquiète les clients en matière de continuité d'approvisionnement, de sécurité et de réglementation. Dans l'histoire de l'informatique, la conception conjointe du matériel et du logiciel remonte au [premier microprocesseur, l'Intel 4004](/yazi/intel-4004-ilk-mikroislemci/).

## Pourquoi est-ce important ?

Des laboratoires chinois comme Moonshot AI et DeepSeek dominent depuis longtemps le classement des modèles ouverts. L'entrée ambitieuse d'Amazon sur ce terrain attise la concurrence des modèles ouverts aux États-Unis. Concevoir le modèle et la puce ensemble est aussi une offensive contre Nvidia dans la bataille de la vitesse et des coûts.

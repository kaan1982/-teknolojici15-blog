---
title: "Une faille critique vieille de 21 ans dans le noyau Linux : des paquets IPv6 contournent le pare-feu"
excerpt: "Un bug de dépassement présent dans le noyau depuis 2006 permet à des fragments IPv6 spécialement conçus de contourner les règles du pare-feu ; des correctifs sont disponibles."
hook: "Le pare-feu surveille la mauvaise porte"
fact: "21 ans"
factLabel: "Durée de la faille dans le noyau"
category: "Actualité"
---
Une faille critique présente dans le noyau Linux depuis environ 21 ans permet à des attaquants distants de contourner les règles du pare-feu à l'aide de paquets IPv6 spécialement conçus. Référencée CVE-2026-139281, la faille a été rendue publique le 3 décembre. Red Hat l'a classée "critique" et lui a attribué une note de 9,1 sur 10.

## Où se trouve le bug ?

Le problème se situe dans le suivi des connexions (conntrack) de Netfilter, le système sur lequel reposent les pare-feu sous Linux. Une fonction introduite avec la version 2.6.15, publiée en janvier 2006, stocke une information de position dans une variable de seulement 8 bits lorsqu'elle réassemble des paquets IPv6 fragmentés. Quand la chaîne d'en-têtes d'extension du paquet dépasse 255 octets, ce nombre déborde, repart à zéro et pointe vers le mauvais octet.

Résultat : le pare-feu et le noyau ne voient pas la même chose. Dans l'exemple des développeurs du noyau, conntrack croit que le trafic se dirige vers le port UDP 53, utilisé par le DNS, alors que les données atteignent en réalité un service à l'écoute sur UDP 9999. L'attaquant n'a besoin ni de mot de passe ni d'aucune interaction de l'utilisateur.

## Qui l'a découverte, et que faire ?

La faille a été découverte par Jérémy Jean, de l'ANSSI, l'agence française de cybersécurité. Le correctif est un petit patch qui fait passer la variable de 8 bits à un entier complet. Les versions corrigées du noyau sont 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65 et 7.3.6. Debian 12 et 13 figurent parmi les systèmes touchés ; Canonical a quant à lui jugé la faille de gravité moyenne, avec une note de 6,9. En attendant le correctif, Red Hat recommande de désactiver IPv6 sur les systèmes qui n'en ont pas besoin.

## Pourquoi c'est important

Linux fait tourner la majorité des serveurs, le cloud et les box internet domestiques. Qu'un nombre ne tenant pas dans un seul octet soit passé inaperçu pendant deux décennies montre combien de temps un vieux code peut rester porteur de risques. Nous avions expliqué ce qui se passe quand les nombres ne tiennent plus dans [notre article sur le bug de l'an 2038](/yazi/2038-problemi/).

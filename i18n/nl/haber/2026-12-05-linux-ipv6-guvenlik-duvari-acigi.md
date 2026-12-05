---
title: "Kritiek lek van 21 jaar oud in de Linux-kernel: IPv6-pakketten omzeilen de firewall"
excerpt: "Een overloopfout die sinds 2006 in de kernel zit, laat speciaal geprepareerde IPv6-fragmenten firewallregels omzeilen; patches zijn beschikbaar."
hook: "De firewall kijkt naar de verkeerde deur"
fact: "21 jaar"
factLabel: "Zo lang zat het lek in de kernel"
category: "Nieuws"
---
Een kritiek lek dat ongeveer 21 jaar in de Linux-kernel zat, stelt aanvallers op afstand in staat om met speciaal geprepareerde IPv6-pakketten firewallregels te omzeilen. Het lek, bekend als CVE-2026-139281, werd op 3 december breed openbaar gemaakt. Red Hat stufte het in als "kritiek" en gaf het een score van 9,1 op 10.

## Waar zit de fout?

Het probleem zit in het onderdeel voor verbindingsregistratie (conntrack) van Netfilter, het systeem waarop firewalls in Linux draaien. Een functie die kwam met versie 2.6.15, uitgebracht in januari 2006, bewaart bij het samenvoegen van gefragmenteerde IPv6-pakketten een positiegegeven in een variabele van slechts 8 bits. Als de keten van extensieheaders van het pakket langer wordt dan 255 bytes, loopt dat getal over, begint het opnieuw bij nul en wijst het naar de verkeerde byte.

Het gevolg is dat de firewall en de kernel iets anders zien. In het voorbeeld van de kernelontwikkelaars denkt conntrack dat het verkeer naar UDP-poort 53 gaat, die DNS gebruikt, terwijl de data aankomt bij een dienst die luistert op UDP 9999. De aanvaller heeft geen wachtwoord en geen interactie van de gebruiker nodig.

## Wie vond het en wat moet je doen?

Het lek werd gevonden door Jérémy Jean van ANSSI, het Franse agentschap voor cyberbeveiliging. De oplossing is een kleine patch die de variabele van 8 bits omzet naar een integer. De gepatchte kernelversies zijn 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65 en 7.3.6. Debian 12 en 13 zijn getroffen; Canonical gaf het lek juist een gemiddelde ernst met een score van 6,9. Tot de patch er is, raadt Red Hat aan IPv6 uit te schakelen op systemen die het niet nodig hebben.

## Waarom is dit belangrijk?

Linux draait op het grootste deel van de servers, de cloud en thuismodems. Dat een getal dat niet in één byte past twee decennia lang onopgemerkt bleef, laat zien hoe lang oude code risico's kan meedragen. Wat er gebeurt als getallen niet passen, vertelden we in ons [artikel over het 2038-probleem](/yazi/2038-problemi/).

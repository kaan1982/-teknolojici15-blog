---
title: "Kritisk 21 år gammal sårbarhet i Linuxkärnan: IPv6-paket tar sig förbi brandväggen"
excerpt: "Ett överflödesfel som funnits i kärnan sedan 2006 låter specialgjorda IPv6-fragment kringgå brandväggsregler; uppdateringar finns ute."
hook: "Brandväggen tittar på fel dörr"
fact: "21 år"
factLabel: "Så länge fanns felet i kärnan"
category: "Nyheter"
---
En kritisk sårbarhet som funnits i Linuxkärnan i ungefär 21 år gör det möjligt för angripare på distans att kringgå brandväggsregler med specialgjorda IPv6-paket. Sårbarheten, som spåras som CVE-2026-139281, offentliggjordes brett den 3 december. Red Hat klassade den som "kritisk" och gav den 9,1 poäng av 10.

## Var sitter felet?

Problemet finns i anslutningsspårningen (conntrack) i Netfilter, systemet som brandväggar i Linux bygger på. En funktion som kom med version 2.6.15, släppt i januari 2006, lagrar en positionsuppgift i en variabel på bara 8 bitar när den sätter ihop fragmenterade IPv6-paket. När paketets kedja av tilläggshuvuden blir längre än 255 byte slår talet över, börjar om från noll och pekar på fel byte.

Resultatet är att brandväggen och kärnan ser olika saker. I kärnutvecklarnas exempel tror conntrack att trafiken går till UDP-port 53, som DNS använder, medan datan når en tjänst som lyssnar på UDP 9999. Angriparen behöver varken lösenord eller någon interaktion från användaren.

## Vem hittade den och vad ska man göra?

Sårbarheten hittades av Jérémy Jean på ANSSI, Frankrikes myndighet för cybersäkerhet. Rättningen är en liten patch som gör om variabeln från 8 bitar till ett heltal. De patchade kärnversionerna är 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65 och 7.3.6. Debian 12 och 13 är bland de drabbade; Canonical bedömde däremot allvarlighetsgraden som medel och gav 6,9 poäng. Tills patchen finns rekommenderar Red Hat att IPv6 stängs av på system som inte behöver det.

## Varför är det viktigt?

Linux körs på största delen av servrarna, molnet och hemmaroutrarna. Att ett tal som inte får plats i en enda byte gick obemärkt förbi i två decennier visar hur länge gammal kod kan bära på risker. Vad som händer när tal inte får plats berättade vi i vår [artikel om 2038-problemet](/yazi/2038-problemi/).

---
title: "21 Jahre alte kritische Lücke im Linux-Kernel: IPv6-Pakete umgehen die Firewall"
excerpt: "Ein Überlauffehler, der seit 2006 im Kernel steckt, lässt speziell präparierte IPv6-Fragmente Firewall-Regeln umgehen; Patches sind verfügbar."
hook: "Die Firewall bewacht die falsche Tür"
fact: "21 Jahre"
factLabel: "So lange blieb die Lücke im Kernel"
category: "News"
---
Eine kritische Lücke, die seit rund 21 Jahren im Linux-Kernel steckt, erlaubt es Angreifern aus der Ferne, Firewall-Regeln mit speziell präparierten IPv6-Paketen zu umgehen. Die unter CVE-2026-139281 geführte Lücke wurde am 3. Dezember öffentlich bekannt gemacht. Red Hat stufte sie als "kritisch" ein und vergab 9,1 von 10 Punkten.

## Wo liegt der Fehler?

Das Problem steckt in der Verbindungsverfolgung (conntrack) von Netfilter, dem System, auf dem die Firewalls unter Linux beruhen. Eine Funktion, die mit der im Januar 2006 erschienenen Version 2.6.15 kam, speichert beim Zusammensetzen fragmentierter IPv6-Pakete eine Positionsangabe in einer Variablen mit nur 8 Bit. Überschreitet die Kette der Erweiterungsheader 255 Byte, läuft diese Zahl über, beginnt wieder von vorn und zeigt auf das falsche Byte.

Die Folge: Firewall und Kernel sehen unterschiedliche Dinge. Im Beispiel der Kernel-Entwickler glaubt conntrack, der Datenverkehr gehe an UDP-Port 53, den DNS nutzt, während die Daten tatsächlich einen Dienst erreichen, der auf UDP 9999 lauscht. Der Angreifer braucht weder ein Passwort noch eine Aktion des Nutzers.

## Wer hat sie gefunden, und was ist zu tun?

Entdeckt hat die Lücke Jérémy Jean von ANSSI, der französischen Behörde für Cybersicherheit. Die Korrektur ist ein kleiner Patch, der die Variable von 8 Bit auf eine volle Ganzzahl umstellt. Die gepatchten Kernel-Versionen sind 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65 und 7.3.6. Debian 12 und 13 gehören zu den Betroffenen; Canonical bewertete die Lücke dagegen als mittelschwer mit 6,9 Punkten. Bis ein Patch eintrifft, empfiehlt Red Hat, IPv6 auf Systemen abzuschalten, die es nicht benötigen.

## Warum das wichtig ist

Linux läuft auf dem Großteil der Server, in der Cloud und in Heimroutern. Dass eine Zahl, die nicht in ein einziges Byte passt, zwei Jahrzehnte lang unbemerkt blieb, zeigt, wie lange alter Code ein Risiko tragen kann. Was passiert, wenn Zahlen nicht mehr hineinpassen, haben wir in [unserem Artikel zum Jahr-2038-Problem](/yazi/2038-problemi/) erklärt.

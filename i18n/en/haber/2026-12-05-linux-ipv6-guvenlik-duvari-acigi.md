---
title: "21-year-old critical flaw in the Linux kernel: IPv6 packets slip past the firewall"
excerpt: "An overflow bug sitting in the kernel since 2006 lets specially crafted IPv6 fragments bypass firewall rules; patches are out."
hook: "The firewall is watching the wrong door"
fact: "21 years"
factLabel: "How long the flaw hid in the kernel"
category: "News"
---
A critical flaw that has sat in the Linux kernel for about 21 years lets remote attackers bypass firewall rules with specially crafted IPv6 packets. Tracked as CVE-2026-139281, the flaw was publicly disclosed on December 3. Red Hat rated it "critical" and gave it a score of 9.1 out of 10.

## Where is the bug?

The problem lies in the connection tracking (conntrack) part of Netfilter, the system Linux firewalls rely on. A function introduced with version 2.6.15, released in January 2006, stores a position value in a variable of only 8 bits while reassembling fragmented IPv6 packets. When the packet's extension header chain exceeds 255 bytes, this number overflows, wraps around and points to the wrong byte.

As a result, the firewall and the kernel see different things. In the kernel developers' example, conntrack thinks the traffic is headed to UDP port 53, used by DNS, while the data actually reaches a service listening on UDP 9999. The attacker needs neither a password nor any user interaction.

## Who found it, and what should you do?

The flaw was discovered by Jérémy Jean of ANSSI, France's cybersecurity agency. The fix is a small patch that changes the variable from 8 bits to a full integer. The patched kernel versions are 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65 and 7.3.6. Debian 12 and 13 are among those affected; Canonical, for its part, rated the flaw as medium severity with a score of 6.9. Until a patch arrives, Red Hat recommends disabling IPv6 on systems that do not need it.

## Why it matters

Linux runs most servers, the cloud and home routers. A number that does not fit in a single byte going unnoticed for two decades shows how long old code can carry risk. We explained what happens when numbers do not fit in [our 2038 problem article](/yazi/2038-problemi/).

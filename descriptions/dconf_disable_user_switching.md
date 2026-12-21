---
title: "Fjern brugerskifte fra menuen"
version: 1
parent: "Desktop"
source: scripts/dconf_disable_user_switching.sh
parameters:
compatibility:  
  - "22.04"
  - "BorgerPC"
included_in_image: true
hidden: true
uid: "dconf_disable_user_switching"
---

## Beskrivelse
Fjerner muligheden for at skifte bruger fra menuen oppe til højre.
Brugerskifte kan derved kun ske ved logud.

Dette script er blevet testet og virker på Ubuntu 22.04.
Dette script er indbygget i image 5.0.0 og senere. Det er også kørt i forbindelse med opgradering fra 20.04 til 22.04.

## Parametre
Ingen


[🏠 Inici](../README.md) · [2.1 Introducció al hacking ètic →](01-hacking-etic.md)

---

# Context, infraestructura i glossari

La RA2 de C038 es treballa sobre tota la infraestructura del PR1: el marc legal (Codi Penal, RGPD/LOPDGDD i LSSI) i l'acord d'abast; l'escaneig i l'enumeració des del portàtil de l'alumne; l'explotació controlada dels vectors propis del laboratori, i l'informe tècnic amb CVSS i propostes de millora. L'esquema del PR1 hi afegeix l'escaneig de US1, US2, US3 i US4 amb Nmap, Nessus i OpenVAS.

| Màquina | Serveis (PR1) | IP Host-Only (exemple) | Paper a la RA2 |
|---|---|---|---|
| UD1 | Ubuntu 26.04 Desktop, Nmap | 192.168.62.50 | **Auditor**: escaneig i anàlisi |
| US1 | DHCP, DNS primari, Apache (systeminfo, systemstatus), Webalizer, gateway | 192.168.62.131 | Objectiu |
| US2 | DNS secundari + NGINX reverse proxy | 192.168.62.132 | Objectiu |
| US3 | FOG, iPXE (TFTP + Apache), RADIUS | 192.168.62.133 | Objectiu |
| US4 | Serveis pendents de definir al laboratori de referència | 192.168.62.134 | Objectiu |
| WS1 | AD DS, DNS 3r nivell (grupo3.devasix.cloud), DHCP | 192.168.62.60 | Objectiu |
| WC1 | Windows 11 unit al domini | 192.168.62.70 | Objectiu |
| Kali | *Opcional.* Kali Linux amb les eines d'auditoria ja instal·lades | 192.168.62.80 | Auditor alternatiu a UD1 |
| Metasploitable 2 | *Opcional.* VM vulnerable a propòsit; només a la Host-Only, mai amb NAT ni Bridge | 192.168.62.81 | Objectiu segur per a la PoC (2.7) |

Servidors de Vagrant: Ubuntu Server 22.04. Instal·lacions manuals: Ubuntu 26.04 LTS. Les IP i el domini són els del laboratori de referència; cada grup fa servir els seus. Totes les màquines del PR1 són obligatòries; Kali i Metasploitable són opcionals i serveixen per practicar sense risc.

### Glossari imprescindible

| Terme | Definició breu |
|---|---|
| Actiu | Qualsevol recurs amb valor per a l'organització (servidor, servei, dada, persona). |
| Vulnerabilitat | Debilitat d'un actiu que una amenaça pot aprofitar (error de programari, mala configuració). |
| Amenaça / risc | Amenaça: qui o què pot causar dany. Risc = probabilitat que passi × impacte si passa. |
| Exploit / payload | Exploit: tècnica o codi que aprofita una vulnerabilitat. Payload: el que s'executa després. |
| CVE / CWE | CVE: identificador públic d'una vulnerabilitat concreta. CWE: categoria del tipus de debilitat. |
| CVSS | Sistema de puntuació de 0 a 10 de la gravetat d'una vulnerabilitat (versió vigent 4.0, FIRST). |
| RoE | Rules of Engagement: acord d'abast que fixa què, quan, com i fins on es pot provar. |
| PoC | Proof of Concept: demostració controlada que una vulnerabilitat és explotable. |
| Fals positiu | L'eina avisa d'una vulnerabilitat que no existeix (per exemple, per versió amb pegat retroportat). |
| OSINT | Intel·ligència de fonts obertes: informació pública obtinguda sense interactuar amb l'objectiu. |

---

[🏠 Inici](../README.md) · [2.1 Introducció al hacking ètic →](01-hacking-etic.md)

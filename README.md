# 📘 Wiki de Hacking ètic · PR1 · RA2

**C038 (MP22) Ciberseguretat i hacking ètic · CFGS ASIX, perfil Ciberseguretat · Curs 2026-2027**

Benvingut/da a la wiki de la **RA2: Analitza la seguretat aplicant les tècniques d'una possible amenaça**. És una mini wiki: cada pàgina explica breument els conceptes d'un apartat, amb algun esquema quan ajuda, i acaba amb el que has de lliurar. Des de cada pàgina pots passar a l'anterior, a la següent o tornar aquí.

> **Regla d'or:** sense autorització escrita no hi ha hacking ètic. Totes les proves es fan només sobre les màquines del teu grup i per la xarxa Host-Only. No s'escaneja mai la interfície Bridge de US1, la xarxa de l'aula ni les màquines d'altres grups.

## 🧭 Comença aquí

- [Context, infraestructura i glossari](wiki/00-context.md): les màquines del PR1 i els conceptes bàsics.

## ⚖️ Marc ètic i legal

| Apartat | Què has de saber |
|---|---|
| [2.1](wiki/01-hacking-etic.md) | Què és el hacking ètic, els tipus de hacker i de prova, les fases d'una auditoria, la Cyber Kill Chain i MITRE ATT&CK |
| [2.2 · 2.2.1](wiki/02-codi-penal.md) | Quins delictes informàtics recull el Codi Penal (197, 197 bis, 197 ter, 264...) i per què l'autorització ho canvia tot |
| [2.2.2](wiki/03-proteccio-dades.md) | Què és una dada personal, els principis del RGPD, l'encarregat del tractament, les bretxes en 72 h i les sancions |
| [2.2.3](wiki/04-lssi-ce.md) | Quines webs i serveis regula la LSSI-CE, la informació obligatòria, les galetes i el correu comercial |
| [2.3](wiki/05-riscos-i-limits-dades.md) | Les regles d'enfrontament (RoE), què pots tocar i què no, i quan t'has d'aturar |

## 🛠️ Auditoria tècnica

| Apartat | Què has de saber |
|---|---|
| [2.4](wiki/06-protocols-i-auditories.md) | Protocols segurs i insegurs, tipus d'auditoria i metodologies (NIST SP 800-115, PTES, ISO 27001, ENS) |
| [2.5](wiki/07-recollida-informacio.md) | Recollida passiva (OSINT, DNS) i activa (Nmap): descobrir màquines, ports, serveis i versions |
| [Eina: Nmap](wiki/07a-eina-nmap.md) | Instal·lació, descobriment d'hosts, tipus d'escaneig, detecció de serveis i SO, NSE i com desar els resultats |
| [2.6](wiki/08-analisi-vulnerabilitats.md) | CVE, CWE i NVD, la nota CVSS 4.0, com prioritzar (KEV, EPSS), escàners i falsos positius |
| [2.7](wiki/09-explotacio.md) | Exploit, payload i escalada de privilegis, Metasploit, la PoC i els atacs habituals amb la seva mitigació |
| [2.8](wiki/10-informe.md) | Com s'escriu l'informe: resum executiu, fitxes de troballes i pla de remediació |

## 🎬 Demostracions per a classe

Guies pas a pas pensades perquè el professor les faci en directe i l'alumnat les segueixi. Lligades als apartats 2.4–2.8 i fetes només sobre les màquines del PR1 o Metasploitable a la Host-Only.

- [Índex de demostracions](wiki/demos/README.md): de moment, Nessus (2.6) i explotació amb Metasploit (2.7) ja estan desenvolupades; la resta arribaran per blocs.

## ➕ Més

- [Activitats opcionals](wiki/11-activitats-opcionals.md): retest, MITRE ATT&CK i auditoria de bastionat amb Lynis.
- [Bibliografia](wiki/12-bibliografia.md)
- 📄 [Tota la guia en un PDF](RA2/PR1_C038_RA2_Guia_alumnat_v5.pdf), per imprimir o llegir sense connexió.

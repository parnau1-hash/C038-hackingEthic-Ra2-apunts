# Hacking ètic · PR1 · RA2 — Guia de l'alumnat

**C038 (MP22) Ciberseguretat i hacking ètic · CFGS ASIX, perfil Ciberseguretat · Curs 2026-2027**

Aquesta guia explica què has de saber i què has de lliurar a la **RA2: Analitza la seguretat aplicant les tècniques d'una possible amenaça**.

📄 **Guia completa en PDF:** [PR1_C038_RA2_Guia_alumnat_v1.pdf](RA2/PR1_C038_RA2_Guia_alumnat_v1.pdf)

> **Regla d'or:** sense autorització escrita no hi ha hacking ètic. Totes les proves es fan només sobre les màquines del teu grup i per la xarxa Host-Only. No s'escaneja mai la interfície Bridge de US1, la xarxa de l'aula ni les màquines d'altres grups.

## Màquines

| Màquina | Paper |
|---|---|
| UD1 (Ubuntu 26.04) | Màquina auditora |
| US1–US4 (Ubuntu Server 22.04, Vagrant) | Objectius |
| WS1 (Windows Server 2025) i WC1 (Windows 11) | Objectius |
| Kali Linux | *Opcional:* auditor alternatiu a UD1 |
| Metasploitable 2 | *Opcional:* objectiu de pràctiques; només a la Host-Only, mai amb NAT ni Bridge |

## Què has de saber i què has de lliurar

| Apartat | Què has de saber | Què has de lliurar |
|---|---|---|
| **2.1** Introducció al hacking ètic | Definició; perfils white, black i grey hat; tipus de prova; fases de l'auditoria; Cyber Kill Chain i MITRE ATT&CK | Explicació amb un exemple del PR1 |
| **2.2.1** Codi Penal | Arts. 197, 197 bis, 197 ter, 264, 264 bis i 264 ter: accés il·legal, interceptació, danys i eines | Taula que relacioni accions possibles al PR1 amb l'article aplicable |
| **2.2.2** Protecció de dades | Principis del RGPD, LOPDGDD, encarregat del tractament, bretxes en 72 h, dades sensibles | Com tractaràs les dades de l'auditoria (on, qui, fins quan) |
| **2.2.3** LSSI-CE | Àmbit, avís legal, galetes, comunicacions comercials, responsabilitat i sancions | Revisió d'una web del PR1 |
| **2.3** Riscos i límits de les dades | Contracte, autorització i RoE; risc del tractament; situacions límit | RoE del grup signat i anàlisi de riscos |
| **2.4** Protocols i auditories | Protocols insegurs i les seves alternatives; com es comproven; ISO 27001, ENS, CIS, NIST SP 800-115 | Taula de protocols del PR1 |
| **2.5** Recollida d'informació | OSINT (passiu) i escaneig (actiu); tipus d'escaneig de Nmap; enumeració; discreció | Mapa de la xarxa i taula de serveis |
| **2.6** Anàlisi de vulnerabilitats | CVE, CWE, NVD, CVSS 4.0, KEV i EPSS; Nessus i OpenVAS; falsos positius | Taula de vulnerabilitats prioritzada |
| **2.7** Explotació | Exploit, payload, escalada de privilegis, PoC controlada; parelles atac → mitigació | Fitxa de la PoC i mitigació |
| **2.8** Informe i proposta de millora | Resum executiu i informe tècnic; fitxes de troballes; pla de remediació | Informe en PDF |

## Activitats opcionals

| Codi | Activitat |
|---|---|
| E1 | Retest: aplicar 2–3 mitigacions del 2.7 i tornar a escanejar per demostrar que la troballa ha desaparegut |
| E2 | Associar les troballes a tàctiques i tècniques de MITRE ATT&CK i a la Cyber Kill Chain |
| E3 | Auditoria de bastionat amb Lynis a US1 i pla de securització prioritzat |

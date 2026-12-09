[← Eina: Nmap](07a-eina-nmap.md) · [🏠 Inici](../README.md) · [2.7 · Explotació de vulnerabilitats →](09-explotacio.md)

---

# 2.6 · Anàlisi de vulnerabilitats

Un cop saps quins serveis i versions hi ha a cada màquina (apartat 2.5), toca esbrinar quins d'aquests serveis són vulnerables i quina importància té cada problema.

## Què és una vulnerabilitat

Una **vulnerabilitat** és una debilitat d'un programari, d'una configuració o d'un procés que un atacant pot aprofitar. No totes vénen d'un error de programació: una contrasenya per defecte, un servei obert a tothom o una transferència de zona DNS permesa també ho són.

Cal distingir tres paraules que sovint es barregen:

- **Vulnerabilitat:** la debilitat (per exemple, Apache mostra `server-status` a qualsevol).
- **Amenaça:** qui o què la pot aprofitar (un alumne curiós, un programa maliciós).
- **Risc:** la combinació de la probabilitat que passi i l'impacte que tindria.

## CVE, CWE i NVD

- **CVE** (*Common Vulnerabilities and Exposures*) és l'identificador únic d'una vulnerabilitat concreta d'un producte, amb el format `CVE-any-número` (per exemple, CVE-2024-6387, la vulnerabilitat «regreSSHion» d'OpenSSH).
- **CWE** (*Common Weakness Enumeration*) és el tipus d'error que hi ha darrere (per exemple, CWE-287, autenticació incorrecta). Un CWE agrupa molts CVE.
- **NVD** (*National Vulnerability Database*, del NIST) és la base de dades on cada CVE té la descripció, les versions afectades i la puntuació CVSS.

## CVSS: com es puntua la gravetat

El **CVSS** (*Common Vulnerability Scoring System*) dona una nota de 0 a 10 a cada vulnerabilitat. La versió actual és la **4.0** (2023), tot i que encara trobaràs moltes puntuacions en 3.1. **Indica sempre la versió** quan escriguis una nota.

El CVSS 4.0 té quatre grups de mètriques:

- **Base:** les característiques pròpies de la vulnerabilitat (si s'ataca per xarxa, si cal estar autenticat, si cal interacció de l'usuari, l'impacte en confidencialitat, integritat i disponibilitat). És l'única obligatòria.
- **Threat (amenaça):** si ja hi ha exploits públics o s'està fent servir.
- **Environmental (entorn):** com afecta al teu sistema concret.
- **Supplemental:** informació extra que no canvia la nota.

| Nota | Gravetat |
|---|---|
| 0.0 | Cap |
| 0.1 – 3.9 | Baixa |
| 4.0 – 6.9 | Mitjana |
| 7.0 – 8.9 | Alta |
| 9.0 – 10.0 | Crítica |

La nota va acompanyada d'un **vector**, una cadena com `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/...` que explica d'on surt el número. El pots calcular a la calculadora oficial de FIRST.

## Prioritzar: no tot és igual d'urgent

Una nota alta no vol dir necessàriament que s'hagi d'arreglar primer. Per prioritzar es fan servir també:

- **CISA KEV** (*Known Exploited Vulnerabilities*): catàleg de vulnerabilitats que se sap que s'estan aprofitant en atacs reals. Si un CVE hi és, és urgent.
- **EPSS** (*Exploit Prediction Scoring System*): probabilitat (de 0 a 1) que una vulnerabilitat s'aprofiti en els propers 30 dies.
- **Context:** un servei exposat a tota la xarxa és més urgent que un d'accessible només des de la màquina mateixa.

## Escàners de vulnerabilitats

Un **escàner de vulnerabilitats** compara els serveis i versions que troba amb una base de dades de vulnerabilitats conegudes i genera un informe.

- **Nessus Essentials:** versió gratuïta de Nessus (fins a 16 IP). Molt fàcil d'usar, però propietària i amb registre.
- **OpenVAS / Greenbone Community Edition:** alternativa **lliure i de codi obert**, sense límit d'IP. És l'escàner de referència quan no es vol una eina propietària.
- **Scripts NSE de Nmap:** per exemple `nmap --script vuln 192.168.62.131`. Útils per a comprovacions ràpides.

### Nessus i OpenVAS: en què s'assemblen i en què es diferencien

Tots dos fan el mateix cicle (descobrir serveis → comparar amb una base de vulnerabilitats → informe amb CVE i CVSS), i pots fer servir qualsevol dels dos per a la RA2.

| | Nessus Essentials | OpenVAS / Greenbone CE |
|---|---|---|
| Llicència | Propietària, gratuïta amb registre | Lliure i de codi obert |
| Límit | Fins a 16 IP | Sense límit |
| Base de vulnerabilitats | *Plugins* de Tenable | *Feed* de la comunitat Greenbone (NVTs) |
| Interfície | Web (port 8834) | Web (GSA, port 9392) |
| Instal·lació | Un paquet, ràpida | Més passos (el *feed* triga a sincronitzar) |

**OpenVAS** és en realitat el motor d'escaneig dins de la suite **Greenbone**; la part web s'anomena **GSA** (Greenbone Security Assistant). El vocabulari propi: una **Target** és la màquina o rang a escanejar, una **Task** és l'escaneig configurat, i els *plugins* s'anomenen **NVT** (*Network Vulnerability Tests*). Tens una demo pas a pas a [Demo D8 · OpenVAS](demos/D8-openvas.md).

## Falsos positius

Un **fals positiu** és una vulnerabilitat que l'escàner diu que hi és, però en realitat no hi és. El cas més habitual a Ubuntu és el **backporting**: Canonical corregeix l'error però manté el número de versió (per exemple, OpenSSH 8.9p1 amb el pegat aplicat). L'escàner veu «8.9p1» i creu que és vulnerable.

Per això **cada troballa s'ha de verificar** abans de donar-la per bona: comprovar el paquet instal·lat (`apt changelog openssh-server`, el web d'Ubuntu Security), provar-ho a mà o mirar la configuració. Al revés, un **fals negatiu** és una vulnerabilitat real que l'escàner no detecta.

```mermaid
flowchart LR
    A[Escaneig<br/>Nessus / OpenVAS / NSE] --> B[Llista de troballes]
    B --> C{Es pot verificar?}
    C -- No, és fals positiu --> D[Es descarta<br/>i s'explica per què]
    C -- Sí --> E[CVSS amb versió<br/>+ KEV / EPSS + context]
    E --> F[Taula prioritzada]
```

---

> **Què has de lliurar:** una taula de vulnerabilitats amb, per a cada troballa, la màquina, el servei, el CVE (si en té), la nota CVSS indicant la versió, la prioritat, com l'has verificat i si és un fals positiu.

---

[← Eina: Nmap](07a-eina-nmap.md) · [🏠 Inici](../README.md) · [2.7 · Explotació de vulnerabilitats →](09-explotacio.md)

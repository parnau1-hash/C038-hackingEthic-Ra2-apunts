[← 2.5 Recollida d'informació tècnica](07-recollida-informacio.md) · [🏠 Inici](../README.md) · [2.7 Explotació de vulnerabilitats →](09-explotacio.md)

---

# 2.6 · Anàlisi de vulnerabilitats (sistemes, serveis, infraestructures i altres)

**Objectiu.** Interpretar els resultats dels escanejadors, associar-los a CVE i CVSS, prioritzar-los i descartar els falsos positius.

### Teoria

**Identificadors.** **CVE** (Common Vulnerabilities and Exposures, gestionat per MITRE) dona un nom únic a cada vulnerabilitat (CVE-any-número). **NVD** (NIST) hi afegeix la puntuació i les versions afectades. **CWE** en classifica el tipus (per exemple, CWE-89 injecció SQL).

**CVSS 4.0** (FIRST, novembre de 2023) puntua de 0 a 10 amb quatre grups de mètriques: *Base* (propietats intrínseques: vector d'atac, complexitat, privilegis, interacció i impacte), *Threat* (maduresa de l'exploit), *Environmental* (importància a l'entorn concret) i *Supplemental* (informació addicional que no altera la nota). Escala qualitativa: Cap 0,0 · Baixa 0,1–3,9 · Mitjana 4,0–6,9 · Alta 7,0–8,9 · Crítica 9,0–10,0. Molts escanejadors encara mostren CVSS 3.1: cal indicar sempre la versió.

**Prioritzar** no és ordenar per CVSS: també compten si hi ha un exploit públic o s'està explotant (catàleg KEV de la CISA, probabilitat EPSS), si el servei és exposat i quin valor té l'actiu.

| Eina | Tipus | Observacions |
|---|---|---|
| Nessus Essentials (Tenable) | Escanejador de vulnerabilitats | Gratuït fins a 16 IP; requereix registre |
| OpenVAS / Greenbone Community | Escanejador de codi obert | Feed comunitari; la primera sincronització és lenta |
| Nmap NSE (vulners, vuln) | Scripts sobre la versió detectada | Ràpid, però només per versió |

**Falsos positius.** Ubuntu aplica pegats de seguretat sense canviar la versió principal (*backporting*): un OpenSSH «8.9p1» de la 22.04 pot estar corregit tot i que l'eina el marqui vulnerable per versió. Es verifica amb el paquet i l'avís de seguretat (`apt changelog openssh-server`, Ubuntu Security Notices). També hi ha **falsos negatius**: el que l'eina no detecta (errors de configuració, lògica d'aplicació).

### Aplicació al PR1

Objectius del PR1: escanejar US1–US4 amb Nessus i OpenVAS des de UD1 (escaneig autenticat si es pot, perquè dona menys falsos positius), comparar resultats entre eines i comprovar a mà les troballes altes i crítiques.

> **Què has de lliurar:** Taula de vulnerabilitats (màquina, servei, CVE, CVSS amb versió, prioritat, verificació, fals positiu sí/no).

---

[← 2.5 Recollida d'informació tècnica](07-recollida-informacio.md) · [🏠 Inici](../README.md) · [2.7 Explotació de vulnerabilitats →](09-explotacio.md)

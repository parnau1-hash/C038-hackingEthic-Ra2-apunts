[← Context, infraestructura i glossari](00-context.md) · [🏠 Inici](../README.md) · [2.2 Normativa vigent · 2.2.1 Codi Penal →](02-codi-penal.md)

---

# 2.1 · Introducció al hacking ètic

**Objectiu.** Definir el hacking ètic, diferenciar-lo de la delinqüència informàtica i conèixer els perfils i les fases d'un atac.

### Teoria

**Definició.** El hacking ètic és l'aplicació autoritzada de les tècniques d'un atacant per descobrir vulnerabilitats abans que les aprofiti algú amb males intencions. El que el fa ètic no són les eines (són les mateixes) sinó tres condicions: **autorització** escrita del propietari, **abast** definit i **confidencialitat** i lliurament d'un informe amb propostes de millora.

| Perfil | Què fa | Legal? |
|---|---|---|
| White hat | Professional autoritzat: pentester, auditor, equip vermell contractat. | Sí, amb contracte |
| Black hat | Ataca sense permís per benefici, sabotatge o espionatge. | No: delicte |
| Grey hat | Entra sense permís però sense intenció de fer mal i sovint avisa després. | No: segueix sent accés il·legal |
| Red / Blue / Purple team | Atac simulat / defensa i detecció / col·laboració entre tots dos. | Sí, dins l'organització |

**Tipus de prova.** Segons la informació inicial: *caixa negra* (cap informació), *caixa grisa* (informació parcial, per exemple un usuari) i *caixa blanca* (accés a configuració i codi). Segons la posició: *externa* (des d'Internet) o *interna* (des de dins de la xarxa).

**Fases d'una auditoria** (NIST SP 800-115, PTES): 1) planificació i acord d'abast; 2) reconeixement; 3) escaneig i enumeració; 4) anàlisi de vulnerabilitats; 5) explotació; 6) post-explotació; 7) informe. Un atacant real afegeix el manteniment de l'accés i l'esborrament de rastres; l'auditor ho substitueix per la documentació i la neteja dels artefactes que hagi deixat.

**Cicle de vida d'un atac.** La *Cyber Kill Chain* de Lockheed Martin el descriu en set passos: reconeixement, armament, lliurament, explotació, instal·lació, comandament i control (C2) i accions sobre l'objectiu. **MITRE ATT&CK** el detalla en tàctiques (el perquè) i tècniques (el com), i és el llenguatge comú entre atac i defensa.

### Aplicació al PR1

Aplicat al PR1: l'alumne fa una prova **interna de caixa grisa** des de UD1 contra US1–US4 (coneix la topologia però no les contrasenyes), i ha de saber situar cada activitat del projecte en una fase.

> **Què has de lliurar:** Explicació escrita o oral: definició, perfils (white/black/grey hat) i fases, amb una fase del PR1 com a exemple.

---

[← Context, infraestructura i glossari](00-context.md) · [🏠 Inici](../README.md) · [2.2 Normativa vigent · 2.2.1 Codi Penal →](02-codi-penal.md)

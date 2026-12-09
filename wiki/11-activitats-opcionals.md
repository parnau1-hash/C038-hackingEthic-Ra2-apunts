[← 2.8 · Informe i proposta de millora](10-informe.md) · [🏠 Inici](../README.md) · [Bibliografia →](12-bibliografia.md)

---

# Activitats opcionals

Si vols aprofundir, pots fer alguna d'aquestes activitats. No són obligatòries.

## E1. Retest

Un **retest** és tornar a fer la prova després d'aplicar una correcció per comprovar que realment funciona. Tria dues o tres mitigacions de la taula del [2.7](09-explotacio.md), aplica-les i torna a escanejar amb la mateixa eina. Has de mostrar l'abans i el després, i que el servei continua funcionant.

## E2. MITRE ATT&CK

**MITRE ATT&CK** és un catàleg de tàctiques (l'objectiu de l'atacant, com «accés a credencials») i tècniques (com ho fa, per exemple T1110 *Brute Force*). Associa cada troballa i la teva PoC a una tàctica i una tècnica, amb el seu identificador, i situa-les a la fase corresponent de la Cyber Kill Chain.

## E3. Auditoria de bastionat amb Lynis

El **bastionat** (*hardening*) és reduir la superfície d'atac d'un sistema. **Lynis** és una eina que revisa la configuració d'un Linux i dona un **índex d'enduriment** de 0 a 100. Executa `sudo lynis audit system` a US1, interpreta els avisos i suggeriments, aplica'n una part i torna a passar Lynis per veure com millora l'índex.

```mermaid
flowchart LR
    A[Lynis: índex inicial] --> B[Pla de securització<br/>prioritzat]
    B --> C[Aplicar canvis]
    C --> D[Lynis: índex final]
```

---

> **Què has de lliurar (si en fas alguna):** E1, l'abans i el després documentats; E2, la taula amb tàctiques i tècniques justificades; E3, el pla prioritzat i la millora de l'índex.

---

[← 2.8 · Informe i proposta de millora](10-informe.md) · [🏠 Inici](../README.md) · [Bibliografia →](12-bibliografia.md)

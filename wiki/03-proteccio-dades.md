[← 2.2 Normativa vigent · 2.2.1 Codi Penal](02-codi-penal.md) · [🏠 Inici](../README.md) · [2.2.3 LSSI-CE →](04-lssi-ce.md)

---

# 2.2.2 · Llei orgànica de protecció de dades (RGPD i LOPDGDD)

**Objectiu.** Aplicar els principis del RGPD i de la LOPDGDD a les dades personals que es troben durant una auditoria i al disseny dels laboratoris.

### Teoria

**Marc.** El Reglament (UE) 2016/679 (RGPD) s'aplica directament a tota la UE; la Llei orgànica 3/2018 (LOPDGDD) el completa a Espanya i hi afegeix els drets digitals. Sovint es parla de la «LOPD», però la llei de 1999 està derogada i la vigent és la LOPDGDD. Autoritats de control: AEPD i, per al sector públic català, l'APDCAT.

| Concepte | Què diu | Què vol dir per a l'auditor |
|---|---|---|
| Principis (art. 5 RGPD) | Licitud, lleialtat i transparència; limitació de la finalitat; minimització; exactitud; limitació del termini; integritat i confidencialitat; responsabilitat proactiva. | Només recull les dades imprescindibles per demostrar la troballa i les esborra en acabar. |
| Bases jurídiques (art. 6) | Consentiment, contracte, obligació legal, interessos vitals, interès públic, interès legítim. | L'auditor tracta dades en nom del client: la base és la del client. |
| Encarregat del tractament (art. 28) | Qui tracta dades per compte d'un responsable necessita un contracte amb instruccions i garanties. | El contracte d'auditoria ha d'incloure aquesta clàusula. |
| Seguretat (art. 32) | Mesures tècniques i organitzatives adequades al risc (xifratge, pseudonimització, control d'accés). | Informes i evidències xifrats; accés només de l'equip. |
| Bretxa (arts. 33 i 34) | Notificar a l'autoritat en 72 h i, si el risc és alt, als afectats. | Si l'auditor provoca o descobreix una bretxa, ho comunica al responsable de seguida. |
| Drets (arts. 15–22) | Accés, rectificació, supressió, limitació, portabilitat i oposició. | Les dades trobades no es poden reutilitzar per a res més. |
| Sancions (art. 83) | Fins a 20 milions d'euros o el 4 % de la facturació anual mundial. | El risc econòmic justifica les auditories. |

**Dades sensibles** (art. 9: salut, ideologia, biomètriques, etc.): si apareixen durant una prova, no es copien; es documenta només que l'accés era possible.

### Aplicació al PR1

Els laboratoris del PR1 s'han de dissenyar amb **dades fictícies** (usuaris de prova a l'AD, bases de dades MariaDB d'exemple). Si un escaneig troba dades reals (per exemple, al Webalizer de US1 amb IP de visitants), l'informe les ha d'anonimitzar.

> **Què has de lliurar:** Explicació dels principis aplicats a un cas del PR1 i proposta de tractament de les dades d'auditoria (on es desen, qui hi accedeix, quan s'esborren).

---

[← 2.2 Normativa vigent · 2.2.1 Codi Penal](02-codi-penal.md) · [🏠 Inici](../README.md) · [2.2.3 LSSI-CE →](04-lssi-ce.md)

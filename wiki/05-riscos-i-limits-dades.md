[← 2.2.3 LSSI-CE](04-lssi-ce.md) · [🏠 Inici](../README.md) · [2.4 Comprovació de protocols de seguretat. Auditories →](06-protocols-i-auditories.md)

---

# 2.3 · Riscos i límits de la utilització de dades

**Objectiu.** Saber on acaba el que l'auditor pot fer i amb les dades que obté, i avaluar el risc de tractar-les.

### Teoria

**Documents que fixen els límits.** 1) **Contracte** i acord de confidencialitat (NDA). 2) **Autorització escrita** signada per qui té potestat sobre els sistemes. 3) **Rules of Engagement (RoE)**, l'acord d'abast operatiu.

| Apartat del RoE | Contingut |
|---|---|
| Abast | Adreces, dominis i serveis inclosos i **exclosos** explícitament. |
| Finestra temporal | Dies i hores en què es pot provar; congelació de canvis. |
| Tècniques | Permeses (escaneig, explotació controlada) i prohibides (DoS, enginyeria social, esborrar dades). |
| Contactes | Persona de contacte i procediment d'aturada d'emergència si alguna cosa falla. |
| Dades | Què es pot copiar (mostres mínimes), com es xifra, on es desa i quan es destrueix. |
| Lliurament | Format i destinataris de l'informe; classificació (TLP). |

**Riscos de la informació obtinguda.** Contrasenyes, hashes, fitxers de configuració i dades personals són informació d'alt valor: si es filtren de l'equip auditor, l'auditoria ha creat la bretxa. Per mesurar-ho es fa servir la fórmula risc = probabilitat × impacte i, quan el tractament comporta risc alt per a les persones, una avaluació d'impacte (AIPD, art. 35 RGPD).

**Situacions límit.** Trobar dades d'un tercer fora de l'abast, credencials vàlides d'un servei extern o evidències d'un atac real en curs. La regla és aturar-se, no anar més enllà i informar el contacte del RoE.

### Aplicació al PR1

RoE d'exemple per al PR1: abast 192.168.62.131–134 (i opcionalment .60 i .70); exclosos: interfície Bridge de US1, xarxa interna d'altres grups, Proxmox i NAT; prohibit: DoS i esborrar dades; contacte: professorat; dades: només captures, xifrades a UD1, esborrades en acabar el curs.

> **Què has de lliurar:** RoE complet del grup per al PR1, signat per tots els membres, i anàlisi de riscos de les dades que es recolliran.

---

[← 2.2.3 LSSI-CE](04-lssi-ce.md) · [🏠 Inici](../README.md) · [2.4 Comprovació de protocols de seguretat. Auditories →](06-protocols-i-auditories.md)

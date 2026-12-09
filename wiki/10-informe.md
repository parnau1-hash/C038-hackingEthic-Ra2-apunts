[← 2.7 Explotació de vulnerabilitats](09-explotacio.md) · [🏠 Inici](../README.md) · [Activitats opcionals →](11-activitats-opcionals.md)

---

# 2.8 · Realització d'informes i proposta de millora

**Objectiu.** Redactar un informe que serveixi alhora a la direcció (decidir) i als tècnics (corregir).

### Teoria

**Dos públics, dues parts.** El **resum executiu** (1 pàgina, sense argot) explica el nivell de risc global, les 3–5 troballes més greus i què cal decidir. L'**informe tècnic** detalla cada troballa perquè un tècnic la pugui reproduir i corregir.

| Apartat | Contingut |
|---|---|
| 1. Resum executiu | Risc global, troballes principals, recomanacions prioritàries. |
| 2. Abast i metodologia | RoE, dates, màquines, eines i versions, estàndard seguit (NIST SP 800-115, PTES). |
| 3. Troballes | Una fitxa per vulnerabilitat (vegeu l'exemple). |
| 4. Pla de remediació | Mesures ordenades per prioritat i esforç: immediat, curt i mitjà termini. |
| 5. Annexos | Sortides d'eines, captures, llista de ports, glossari. |

```
ID: PR1-03            Títol: Transferència de zona DNS permesa a qualsevol client
Actiu: US1 (192.168.62.131) · bind9 · 53/tcp          CVSS: 5.3 (CVSS 3.1, AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N)
Descripció: el servidor respon a peticions AXFR de qualsevol IP i revela tots els noms i adreces de la zona.
Evidència: dig axfr <domini> @192.168.62.131 retorna 14 registres (captura 7).
Impacte: facilita el reconeixement de tota la infraestructura.
Recomanació: allow-transfer { 192.168.62.132; }; amb clau TSIG. Verificació: la mateixa ordre des de UD1 ha de fallar.
```

**Bones pràctiques.** Cada afirmació ha de remetre a una evidència; el CVSS s'indica amb el vector i la versió; les recomanacions són concretes i verificables («canviar X per Y», no «millorar la seguretat»); l'informe es classifica (TLP:AMBER) i es lliura xifrat.

### Aplicació al PR1

L'informe del PR1 aplega els resultats dels criteris 2.4–2.7 i les propostes de mitigació de la taula de l'apartat 2.7.

> **Què has de lliurar:** Informe en PDF amb resum executiu, fitxes de troballes (com a mínim cinc) i pla de remediació prioritzat.

---

[← 2.7 Explotació de vulnerabilitats](09-explotacio.md) · [🏠 Inici](../README.md) · [Activitats opcionals →](11-activitats-opcionals.md)

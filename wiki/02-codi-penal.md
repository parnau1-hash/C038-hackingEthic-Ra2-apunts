[← 2.1 Introducció al hacking ètic](01-hacking-etic.md) · [🏠 Inici](../README.md) · [2.2.2 Protecció de dades (RGPD i LOPDGDD) →](03-proteccio-dades.md)

---

# 2.2 Normativa vigent · 2.2.1 Codi Penal

El criteri 2.2 és l'encapçalament de tres lleis que l'auditor ha de conèixer: el Codi Penal (què és delicte), la normativa de protecció de dades (com es tracten les dades personals que trobi) i la LSSI-CE (obligacions dels serveis d'Internet que audita).

## 2.2.1 · Codi Penal

**Objectiu.** Identificar els delictes informàtics del Codi Penal (LO 10/1995) i saber per què una prova sense autorització hi encaixa.

### Teoria

| Article | Conducta | Exemple al laboratori, si no hi hagués autorització |
|---|---|---|
| 197.1 i 197.2 | Descobriment i revelació de secrets: apoderar-se de missatges, documents o dades personals d'altri, o interceptar-ne les comunicacions. | Llegir el correu o els fitxers d'un company. |
| 197 bis.1 | Accedir o facilitar l'accés a un sistema d'informació vulnerant les mesures de seguretat, o mantenir-s'hi contra la voluntat del titular. | Entrar per SSH a la VM d'un altre grup. |
| 197 bis.2 | Interceptar transmissions no públiques de dades informàtiques. | Capturar el trànsit de la xarxa de l'aula amb Wireshark. |
| 197 ter | Produir, adquirir o facilitar programes o contrasenyes amb la finalitat de cometre els delictes anteriors. | Distribuir un diccionari de contrasenyes robades. |
| 197 quinquies | Responsabilitat penal de la persona jurídica pels delictes anteriors. | L'empresa que encarrega una prova il·legal. |
| 264 | Danys informàtics: esborrar, danyar, alterar, suprimir o fer inaccessibles dades o programes aliens, quan el resultat és greu. | Esborrar la zona DNS d'un altre grup. |
| 264 bis | Obstaculitzar o interrompre greument el funcionament d'un sistema aliè. | Un escaneig agressiu o una denegació de servei que fa caure un servidor. |
| 264 ter | Produir o facilitar eines o contrasenyes per cometre els delictes de danys. | — |
| 249.1 | Estafa informàtica (manipulació informàtica per obtenir una transferència no consentida); reubicada per la LO 14/2022. | — |

**La clau és l'autorització.** Els articles 197 bis i 264 parlen d'accés «sense autorització» o de sistemes «aliens». El contracte i l'acord d'abast són el que separa una auditoria d'un delicte: fora de l'abast pactat, l'auditor torna a estar exposat al Codi Penal. Per això a les eines del 197 ter i 264 ter el tipus exigeix la *finalitat* de cometre el delicte: tenir Nmap o Metasploit per auditar no és delicte.

### Aplicació al PR1

Al PR1, l'abast és la Host-Only pròpia. Escanejar la interfície Bridge de US1 o els portàtils dels companys quedaria fora de l'autorització.

> **Què has de lliurar:** Taula que relacioni almenys cinc accions possibles al PR1 amb l'article aplicable i amb la condició que la fa legal.

---

[← 2.1 Introducció al hacking ètic](01-hacking-etic.md) · [🏠 Inici](../README.md) · [2.2.2 Protecció de dades (RGPD i LOPDGDD) →](03-proteccio-dades.md)

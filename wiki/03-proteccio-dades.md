[← 2.2 · Normativa vigent](02-codi-penal.md) · [🏠 Inici](../README.md) · [2.2.3 · LSSI-CE →](04-lssi-ce.md)

---

# 2.2.2 · Protecció de dades (RGPD i LOPDGDD)

## Quines lleis s'apliquen

A Europa, la norma principal és el **Reglament general de protecció de dades (RGPD)**, el Reglament (UE) 2016/679. Com que és un reglament europeu, s'aplica directament a tots els països. A Espanya el completa la **Llei orgànica 3/2018 (LOPDGDD)**, que hi afegeix detalls i els anomenats *drets digitals*.

Sovint encara se sent a parlar de la «LOPD». Era la llei de 1999 i ja està derogada: la vigent és la LOPDGDD. Qui vetlla perquè es compleixi és l'**Agència Espanyola de Protecció de Dades (AEPD)** i, per al sector públic de Catalunya, l'**Autoritat Catalana de Protecció de Dades (APDCAT)**.

## Per què afecta un auditor

Durant una auditoria és molt fàcil trobar dades personals: usuaris de l'Active Directory, correus, IP de visitants d'una web o bases de dades de clients. Encara que no les busquis, quan les tens davant les estàs **tractant**, i per tant has de complir la llei.

## Els principis que has de conèixer

L'article 5 del RGPD fixa els principis bàsics. Els més importants per a un auditor són aquests:

- **Limitació de la finalitat.** Les dades només es poden fer servir per a allò per a què es van obtenir. Les d'una auditoria serveixen per a l'auditoria i prou.
- **Minimització.** Només es recull el que és imprescindible. Per demostrar que una base de dades és accessible n'hi ha prou amb una captura d'una fila, no cal copiar-la sencera.
- **Limitació del termini.** Les dades s'esborren quan ja no calen.
- **Integritat i confidencialitat.** S'han de protegir, per exemple xifrant els informes i les evidències.
- **Responsabilitat proactiva.** No n'hi ha prou amb complir: has de poder demostrar que compleixes.

## Encarregat del tractament

L'empresa que et contracta és la **responsable** de les dades. Tu, com a auditor, les tractes en nom seu: ets l'**encarregat del tractament** (art. 28). Per això el contracte d'auditoria ha d'incloure una clàusula que digui què pots fer amb les dades i com les has de protegir.

## Bretxes de seguretat

Una bretxa és qualsevol incident que fa que unes dades personals es perdin, es filtrin o les vegi qui no hauria de veure-les. El responsable l'ha de notificar a l'autoritat de control en un màxim de **72 hores** (art. 33) i, si el risc per a les persones és alt, també als afectats (art. 34). Si durant una prova provoques o descobreixes una bretxa, ho has de comunicar de seguida.

## Dades sensibles

Algunes dades tenen una protecció especial (art. 9): salut, ideologia, religió, orientació sexual, dades biomètriques o genètiques. Si en trobes, **no les copiïs**: documenta només que s'hi podia accedir.

## Les sancions

Les multes poden arribar a **20 milions d'euros o al 4 % de la facturació anual mundial** de l'empresa (art. 83). Aquesta és una de les raons per les quals les empreses paguen auditories.

## Al PR1

Els laboratoris s'han de dissenyar amb **dades inventades**: usuaris de prova a l'AD i bases de dades MariaDB d'exemple. Si algun escaneig mostra dades reals, per exemple IP de visitants al Webalizer d'US1, a l'informe les has d'anonimitzar.

---

> **Què has de lliurar:** una explicació dels principis aplicada a un cas del PR1 i com tractaràs les dades de l'auditoria: on es desen, qui hi té accés i quan s'esborren.

---

[← 2.2 · Normativa vigent](02-codi-penal.md) · [🏠 Inici](../README.md) · [2.2.3 · LSSI-CE →](04-lssi-ce.md)

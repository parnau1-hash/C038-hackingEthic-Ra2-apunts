[← 2.2.2 Protecció de dades (RGPD i LOPDGDD)](03-proteccio-dades.md) · [🏠 Inici](../README.md) · [2.3 Riscos i límits de la utilització de dades →](05-riscos-i-limits-dades.md)

---

# 2.2.3 · Llei de serveis de la societat de la informació i de comerç electrònic (LSSI-CE)

**Objectiu.** Conèixer les obligacions que la Llei 34/2002 imposa als serveis d'Internet que s'auditen.

### Teoria

**Àmbit.** La LSSI-CE s'aplica als *prestadors de serveis de la societat de la informació*: qualsevol servei prestat a distància, per via electrònica i normalment a títol onerós (webs amb activitat econòmica, botigues en línia, allotjament, publicitat). Una web personal sense activitat econòmica en queda fora.

| Bloc | Obligació principal | Què s'hi pot revisar en una auditoria |
|---|---|---|
| Informació general (art. 10) | Mostrar de manera permanent el nom, el domicili, el correu, el NIF i les dades registrals del titular. | Avís legal visible i complet a la web. |
| Responsabilitat dels intermediaris (arts. 13–17) | Qui allotja o enllaça continguts no en respon si no en té coneixement efectiu, però ha de retirar-los quan el té. | Procediment de retirada i contacte d'abús al servei d'allotjament. |
| Comunicacions comercials (arts. 19–22) | Prohibit el correu comercial no sol·licitat sense consentiment previ (art. 21). | Formularis sense caselles premarcades i baixa senzilla. |
| Galetes (art. 22.2) | Cal consentiment informat abans d'instal·lar galetes no tècniques. | Revisar quines galetes es carreguen abans d'acceptar-les (eines del navegador). |
| Contractació electrònica (arts. 23–29) | Els contractes electrònics són vàlids; cal informar dels passos i confirmar la compra. | Integritat del procés de compra i de la confirmació. |
| Règim sancionador (arts. 38–40) | Infraccions lleus, greus i molt greus, amb multes de fins a 600.000 euros en les molt greus. | — |

**Relació amb la seguretat.** La LSSI-CE no és una llei de ciberseguretat, però una web vulnerable pot fer incomplir-la: un atacant que injecta publicitat o envia correu brossa des del servidor converteix el titular en responsable d'unes comunicacions il·lícites, i un formulari interceptat exposa dades protegides pel RGPD.

### Aplicació al PR1

Les webs del PR1 (Apache a US1, la web individual de tercer nivell i l'EC2) s'han d'analitzar com si fossin d'una empresa: avís legal, política de galetes i formulari de contacte.

> **Què has de lliurar:** Revisió d'una web del PR1 amb una taula d'obligacions de la LSSI-CE (compleix / no compleix / no aplica) justificada.

---

[← 2.2.2 Protecció de dades (RGPD i LOPDGDD)](03-proteccio-dades.md) · [🏠 Inici](../README.md) · [2.3 Riscos i límits de la utilització de dades →](05-riscos-i-limits-dades.md)

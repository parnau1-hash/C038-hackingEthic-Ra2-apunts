[← 2.6 Anàlisi de vulnerabilitats](08-analisi-vulnerabilitats.md) · [🏠 Inici](../README.md) · [2.8 Informe i proposta de millora →](10-informe.md)

---

# 2.7 · Explotació de vulnerabilitats (sistemes, serveis, infraestructures i altres)

**Objectiu.** Entendre com funciona una explotació, fer-la de manera controlada (PoC) i relacionar cada atac amb la seva mitigació.

### Teoria

**Conceptes.** *Exploit*: codi o tècnica que aprofita la vulnerabilitat. *Payload*: el que s'executa després (una ordre, una consola inversa, un agent). *Remot* o *local* segons des d'on s'ataca; l'*escalada de privilegis* passa d'un usuari limitat a administrador. Un framework com **Metasploit** organitza mòduls *exploit*, *auxiliary*, *payload* i *post*, i permet repetir la prova de manera documentada.

**Professional davant de «script kiddie».** L'auditor sap què fa el codi abans d'executar-lo, n'avalua l'impacte (pot fer caure el servei?), treballa amb una instantània prèvia, demostra el mínim necessari (llegir un fitxer de prova, no esborrar res) i ho documenta tot. Executar exploits a cegues, sense entendre'ls, és just el que cal evitar.

| Atac | Mitigació |
|---|---|
| Transferència de zona DNS oberta (AXFR) | `allow-transfer` només cap als secundaris; TSIG |
| Força bruta contra SSH | Autenticació per clau, sense login de root, Fail2ban |
| Enverinament LLMNR/NBT-NS (Responder) + SMB Relay | Desactivar LLMNR i NBT-NS per GPO; signatura SMB obligatòria |
| Kerberoasting / AS-REP Roasting | Contrasenyes llargues o gMSA als comptes de servei; preautenticació Kerberos activada |
| Binaris SUID i cron jobs amb permisos febles | Revisar SUID (GTFOBins); scripts de cron propietat de root i no escrivibles |
| Exportació NFS amb no_root_squash | `root_squash`; NFSv4 amb Kerberos |
| Escapament de contenidors Docker | Sense `--privileged` ni el sòcol de Docker muntat; mode rootless |
| IPMI (hashes RAKP, cipher 0) | Desactivar cipher 0; IPMI en una VLAN de gestió aïllada |
| Impressora per port 9100 (PRET) | Filtrar el port; desactivar protocols no usats; contrasenya d'administració |
| TFTP i pàgines de servidor Apache exposades | Limitar a la Host-Only; `Require ip` a server-status |

### Aplicació al PR1

Al PR1 l'explotació es fa sobre les màquines pròpies amb instantània prèvia i dins del RoE: per exemple, demostrar una transferència de zona de US1 o accedir a les pàgines d'estat d'Apache sense autenticació. Si es vol practicar amb Metasploit sense risc per al PR1, Metasploitable 2 (opcional) ofereix vulnerabilitats conegudes amb exploits documentats.

> **Què has de lliurar:** Fitxa de la PoC (vulnerabilitat, preparació, passos, resultat, impacte, com es desfà) i la mitigació aplicada o proposada.

---

[← 2.6 Anàlisi de vulnerabilitats](08-analisi-vulnerabilitats.md) · [🏠 Inici](../README.md) · [2.8 Informe i proposta de millora →](10-informe.md)

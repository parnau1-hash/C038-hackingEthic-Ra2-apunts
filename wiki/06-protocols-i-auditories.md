[← 2.3 Riscos i límits de la utilització de dades](05-riscos-i-limits-dades.md) · [🏠 Inici](../README.md) · [2.5 Recollida d'informació tècnica →](07-recollida-informacio.md)

---

# 2.4 · Comprovació de protocols de seguretat. Auditories

**Objectiu.** Distingir protocols segurs i insegurs, saber com es verifica la seva configuració i situar-ho dins d'una auditoria alineada amb estàndards.

### Teoria

**Tipus d'auditoria.** Tècnica (configuració i vulnerabilitats) o de compliment (contra una norma); interna o externa; puntual o contínua. Estàndards de referència: ISO/IEC 27001 i 27002, Esquema Nacional de Seguretat (RD 311/2022), CIS Benchmarks (configuració segura per sistema) i NIST SP 800-115 (proves tècniques).

| Protocol insegur | Problema | Alternativa segura | Com es comprova (exemple) |
|---|---|---|---|
| Telnet, FTP, HTTP | Credencials i dades en clar | SSH, SFTP, HTTPS (TLS 1.2/1.3) | Wireshark: es veu la contrasenya en el flux TCP |
| TLS antic (SSLv3, TLS 1.0/1.1) | Xifratges trencats | TLS 1.2 i 1.3 amb xifratges forts | `nmap --script ssl-enum-ciphers -p 443 <IP>` |
| SSH amb contrasenya i algorismes febles | Força bruta, algorismes obsolets | Claus ed25519, sense login de root | `ssh-audit <IP>` |
| DNS amb AXFR obert | Qualsevol descarrega tota la zona | allow-transfer només als secundaris | `dig axfr <domini> @<IP>` |
| SNMP v1/v2c | Comunitat en clar («public») | SNMPv3 amb autenticació i xifratge | `nmap -sU -p 161 --script snmp-info` |
| SMBv1, LDAP en clar | Relay i intercepció | SMBv3 amb signatura, LDAPS (636) | `nmap --script smb2-security-mode -p 445` |
| TFTP, DHCP | Sense autenticació per disseny | Limitar-los a la xarxa que els necessita | Comprovar des de quines xarxes responen |

**Encriptació del canal.** Un protocol segur ha de garantir confidencialitat (xifratge), integritat (MAC o AEAD) i autenticació del servidor (certificat o clau d'amfitrió). Si en falta una, el protocol és vulnerable encara que «vagi xifrat» (per exemple, TLS amb un certificat que el client no verifica).

### Aplicació al PR1

Al PR1 hi ha protocols insegurs per disseny (TFTP i DHCP per a l'arrencada per xarxa, HTTP a les pàgines de systeminfo/systemstatus) i protocols que cal revisar (transferència de zones entre US1 i US2, SSH de Vagrant, certificats Let's Encrypt de la web). L'alumne ha d'explicar per què uns són acceptables amb restriccions i altres no.

> **Què has de lliurar:** Taula de protocols del PR1 (servei, port, segur/insegur, comprovació feta, proposta) i justificació d'un estàndard de referència.

---

[← 2.3 Riscos i límits de la utilització de dades](05-riscos-i-limits-dades.md) · [🏠 Inici](../README.md) · [2.5 Recollida d'informació tècnica →](07-recollida-informacio.md)

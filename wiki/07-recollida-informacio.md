[← 2.4 Comprovació de protocols de seguretat. Auditories](06-protocols-i-auditories.md) · [🏠 Inici](../README.md) · [2.6 Anàlisi de vulnerabilitats →](08-analisi-vulnerabilitats.md)

---

# 2.5 · Recollida d'informació tècnica (sistemes, serveis, infraestructures i altres)

**Objectiu.** Conèixer les tècniques de reconeixement passiu i actiu i saber escollir-les i ajustar-les sense alterar els sistemes.

### Teoria

**Reconeixement passiu (OSINT)**: no toca l'objectiu. Fonts: registres WHOIS i DNS públics, transparència de certificats (crt.sh), cercadors amb operadors avançats (*dorks*), Shodan o Censys, xarxes socials i metadades de documents. **Reconeixement actiu**: interactua amb l'objectiu i deixa rastre als registres.

| Tècnica (Nmap) | Què fa | Quan fer-la servir |
|---|---|---|
| `-sn` | Descobriment d'equips sense escanejar ports | Primer pas: quins equips hi ha |
| `-sS` | Escaneig SYN («mig obert»), requereix root | Per defecte: ràpid i discret |
| `-sT` | Connexió TCP completa | Sense privilegis; queda als registres de l'aplicació |
| `-sU` | Escaneig UDP | DNS, DHCP, TFTP, SNMP: lent, cal limitar ports |
| `-sV / -O` | Versió del servei / sistema operatiu | Base per buscar vulnerabilitats |
| `-sC, --script` | Scripts NSE (enumeració, comprovacions) | Enumeració dirigida |
| `-T0 … -T5` | Plantilles de velocitat | -T2/-T3 en entorns sensibles; -T4 al laboratori |

**Enumeració**: extreure detalls d'un servei ja descobert (usuaris i recursos SMB amb enum4linux-ng o netexec, registres DNS, comunitats SNMP, directoris web). **Discreció**: un escaneig mal ajustat pot saturar un servei fràgil (per exemple, un DHCP o un dispositiu IoT) o disparar alertes; per això es limita l'abast, la velocitat i els scripts intrusius, i s'evita repetir escanejos complets.

### Aplicació al PR1

```
nmap -sn 192.168.62.0/24 --exclude 192.168.62.1          # equips de la Host-Only, sense el portàtil
sudo nmap -sS -sV -O -T3 -p- 192.168.62.131-134 -oA pr1_tcp  # tots els ports TCP, versions i SO, desat en 3 formats
sudo nmap -sU --top-ports 50 192.168.62.131-134 -oA pr1_udp  # UDP: DNS 53, DHCP 67, TFTP 69, SNMP 161...
```

Resultat esperat: topologia (gateway US1, quatre servidors) i mapa de ports: 22, 53, 67, 69, 80, 443, 3306, 1812...

> **Què has de lliurar:** Mapa de la xarxa i taula de serveis per màquina (port, servei, versió), amb les fonts passives i actives fetes servir.

---

[← 2.4 Comprovació de protocols de seguretat. Auditories](06-protocols-i-auditories.md) · [🏠 Inici](../README.md) · [2.6 Anàlisi de vulnerabilitats →](08-analisi-vulnerabilitats.md)

[← 2.5 · Recollida d'informació tècnica](07-recollida-informacio.md) · [🏠 Inici](../README.md) · [2.6 · Anàlisi de vulnerabilitats →](08-analisi-vulnerabilitats.md)

---

# Eina: Nmap

Guia pràctica de Nmap per a l'apartat [2.5 · Recollida d'informació tècnica](07-recollida-informacio.md). Els exemples fan servir les adreces de la xarxa Host-Only del PR1 (US1 és 192.168.62.131); canvia-les per les del teu grup.

## Instal·lació

### Linux (Debian/Ubuntu)

Instal·la Nmap des dels repositoris oficials de la distribució:

```bash
sudo apt update
sudo apt install nmap -y
```

### Linux (RHEL/CentOS/AlmaLinux)

Instal·la Nmap amb el gestor de paquets yum (a les versions recents, `dnf`, que accepta la mateixa sintaxi):

```bash
sudo yum install nmap -y
```

### Windows

1. Descarrega'l des de la [pàgina oficial](https://nmap.org/download.html).
2. Executa l'instal·lador i segueix les instruccions.

## Escaneig bàsic

Nmap s'executa des de la línia d'ordres. Aquí tens exemples pràctics amb diferents opcions.

### Escaneig bàsic d'un sistema amb adreça IP

- Escaneja els 1.000 ports més comuns de l'adreça IP 192.168.62.131.

```bash
nmap 192.168.62.131
```

### Escaneig d'un rang d'IP

- Escaneja tota la subxarxa (254 dispositius potencials).

```bash
nmap 192.168.62.0/24
```

### Escaneig de ports específics

- Escaneja els ports 80 (HTTP) i 443 (HTTPS) en una adreça IP específica.

```bash
nmap -p 80,443 192.168.62.131
```

### Escaneig de tots els ports

- Escaneja els 65.535 ports en lloc dels 1.000 més comuns que revisa per defecte.

```bash
nmap -p- 192.168.62.131
```

### Escaneig ràpid

- Escaneja només els 100 ports més habituals.

```bash
nmap -F 192.168.62.131
```

## Descobriment d'hosts

### Descobrir dispositius en una xarxa local

- Fa un «ping scan» per identificar quins dispositius estan actius a la subxarxa, sense escanejar ports.

```bash
nmap -sn 192.168.62.0/24
```

Exemple de resultat:

```text
Nmap scan report for 192.168.62.131
Host is up (0.0010s latency).
MAC Address: 08:00:27:3A:5B:1C (Oracle VirtualBox virtual NIC)
```

### Escaneig sense descobriment d'hosts

- Omet el ping previ i considera que l'equip està actiu. És útil si el dispositiu bloqueja l'ICMP.

```bash
nmap -Pn 192.168.62.131
```

## Tipus d'escaneig

### Escaneig TCP Connect (-sT)

- Completa la connexió TCP sencera (*three-way handshake*). Es fa servir quan no es tenen permisos root.
- És més lent i més fàcil de detectar, perquè la connexió queda registrada als logs de l'aplicació.

```bash
nmap -sT 192.168.62.131
```

### Escaneig TCP SYN (-sS, escaneig «sigil·lós»)

- Envia paquets SYN sense completar la connexió TCP (SYN → SYN/ACK → RST). És ràpid i genera menys registres.
- Necessita permisos root/sudo. És el mode per defecte quan s'executa amb root.

```bash
sudo nmap -sS 192.168.62.131
```

```mermaid
sequenceDiagram
    participant N as Nmap (UD1)
    participant S as Servidor
    Note over N,S: -sT (connexió completa)
    N->>S: SYN
    S-->>N: SYN/ACK
    N->>S: ACK (connexió oberta, queda al log)
    N->>S: RST
    Note over N,S: -sS (mig obert)
    N->>S: SYN
    S-->>N: SYN/ACK
    N->>S: RST (no s'arriba a obrir)
```

### Escaneigs TCP especials: NULL, FIN i Xmas (-sN, -sF, -sX)

- Envien paquets amb flags TCP inusuals per analitzar com respon el sistema. Serveixen per comprovar regles de tallafocs i IDS.
- No funcionen bé amb sistemes Windows, que responen RST a tot.

```bash
sudo nmap -sN 192.168.62.131
sudo nmap -sF 192.168.62.131
sudo nmap -sX 192.168.62.131
```

### Escaneig ACK (-sA)

- No determina si un port és obert, sinó si està filtrat per un tallafocs.

```bash
sudo nmap -sA 192.168.62.131
```

### Escaneig UDP (-sU)

- Escaneja ports UDP (DNS, SNMP, DHCP, etc.). És molt més lent que l'escaneig TCP.

```bash
sudo nmap -sU 192.168.62.131
```

### Idle Scan o escaneig amb zombie (-sI)

Escenari: l'atacant escaneja un objectiu utilitzant un tercer equip, el zombie, de manera que l'objectiu només veu la IP del zombie.

- Pas previ: comprovar que el zombie és utilitzable (cal que generi IPID incremental i que tingui poc trànsit).

```bash
sudo nmap -O -v 192.168.62.70
sudo nmap --script ipidseq -p 445 192.168.62.70
```

- Escaneig: s'utilitza el zombie (WC1, 192.168.62.70, port 445) per escanejar l'objectiu (US4, 192.168.62.134).

```bash
sudo nmap -Pn -sI 192.168.62.70:445 -p 22,80 192.168.62.134
```

Com funciona:

- Es consulta l'IPID del zombie, s'envia un SYN a l'objectiu falsificant la IP del zombie i es torna a consultar l'IPID.
- Si l'IPID ha pujat 2, el port és obert. Si només ha pujat 1, és tancat o filtrat.
- L'objectiu mai veu la IP real de l'atacant, d'aquí el seu nivell d'anonimat.

```mermaid
sequenceDiagram
    participant A as Atacant (UD1)
    participant Z as Zombie (WC1)
    participant O as Objectiu (US4)
    A->>Z: SYN/ACK
    Z-->>A: RST (IPID = X)
    A->>O: SYN amb IP origen falsa del zombie
    O-->>Z: SYN/ACK (si el port és obert)
    Z-->>O: RST (IPID = X+1)
    A->>Z: SYN/ACK
    Z-->>A: RST (IPID = X+2 → obert, X+1 → tancat o filtrat)
```

Si `ipidseq` no diu que l'IPID és incremental (els sistemes moderns sovint el generen aleatori), l'equip no serveix de zombie.

## Detecció de serveis i sistema operatiu

### Detecció de versions de serveis (-sV)

- Identifica el programari i la versió que s'executa en cada port obert (per exemple, Apache 2.4.52).

```bash
nmap -sV 192.168.62.131
```

### Detectar el sistema operatiu (-O)

- Detecta el sistema operatiu del dispositiu (Linux, Windows, etc.). Necessita permisos root/sudo.

```bash
sudo nmap -O 192.168.62.131
```

### Escaneig agressiu (-A)

- Combina detecció de sistema operatiu, detecció de versions, scripts per defecte i traceroute.

```bash
sudo nmap -A 192.168.62.131
```

## Nmap Scripting Engine (NSE)

### Escaneig amb scripts

- Executa scripts del Nmap Scripting Engine per detectar vulnerabilitats conegudes.
- Es poden utilitzar també categories com default, safe o discovery.

```bash
nmap --script vuln 192.168.62.131
```

## Rendiment i resultats

### Control de la velocitat (timing)

- Ajusta la velocitat de l'escaneig, de -T0 (paranoic, molt lent) a -T5 (molt agressiu). -T4 és un bon equilibri en xarxes locals.

```bash
nmap -T4 192.168.62.131
```

### Guardar els resultats en un fitxer

- Desa la sortida en format text. També existeixen -oX (XML), -oG (grepable) i -oA (els tres formats principals alhora).

```bash
nmap -oN resultat.txt 192.168.62.131
```

> **Nota:** només s'han d'escanejar sistemes propis o amb autorització explícita, ja que escanejar xarxes alienes pot ser il·legal. Al PR1, només la xarxa Host-Only del teu grup.

---

[← 2.5 · Recollida d'informació tècnica](07-recollida-informacio.md) · [🏠 Inici](../README.md) · [2.6 · Anàlisi de vulnerabilitats →](08-analisi-vulnerabilitats.md)

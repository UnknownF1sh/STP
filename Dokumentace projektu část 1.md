# Dokumentace projektu, část 1

## Účel

Tento dokument zachycuje aktuální stav serveru a zapojení testovací sítě po přípravě serveru k provozu.

## Síťová topologie

Použitá síť obsahuje router Technicolor TG3442DE, unmanaged switch NETGEAR GS108 a server `lab01`. Ethernetový kabel serveru je zapojen do portu 6 switche. Jedoduchou vizualizaci lze najít v souboru topologie.png


## Server

| Položka | Zjištěná hodnota |
|---|---|
| Název zařízení | `lab01` |
| Operační systém | Ubuntu 26.04.1 LTS, kódové označení `resolute` |
| Jádro | Linux `7.0.0-42-generic` |
| Architektura | x86-64 |
| Základní deska | Gigabyte X79-UP4 |
| Procesor | Intel Core i7-4930K @ 3.40 GHz, 12 logických procesorů |
| Paměť | 48 GB |
| Disk | 256,2 GB; oddíly EFI, `/boot` a LVM |
| Kořenový svazek | LVM, ext4, velikost 98 GB;  13 GB obsazeno a 81 GB volných |

Server byl připraven k provozu výměnou původního napájecího zdroje za nový. Na server byl nainstalován systém Ubuntu 26.04.1 LTS.

## Síťová konfigurace serveru

| Položka | Zjištěná hodnota |
|---|---|
| Rozhraní | `eno1` |
| IPv4 adresa | `192.168.0.55/24` |
| Způsob přidělení IPv4 | DHCP; adresa `192.168.0.55` je pro server vyhrazena|
| Síť | `192.168.0.0/24` |
| Výchozí brána | `192.168.0.1` |
| DHCP pool | Rozsah `192.168.0.2` až `192.168.0.253` |
| DNS servery | `31.30.90.11`, `31.30.90.12`, `2a00:11b4:4110::a`, `2a00:11b4:4110::b` |
| Vyjednaná rychlost a duplex | 1 000 Mb/s, full duplex |
| Automatické vyjednávání | Zapnuto |

Server má také aktivní IPv6 adresy. Jejich hodnoty nejsou v této dokumentaci uvedeny.

## Příprava a ověření

Server byl připojen do portu 6 switche NETGEAR GS108. Výpis síťového rozhraní potvrzuje aktivní linku a `ethtool` uvádí rychlost 1 000 Mb/s, full duplex a zapnuté automatické vyjednávání. Síťové výpisy potvrzují adresu `192.168.0.55/24` získanou přes DHCP a výchozí bránu `192.168.0.1`.

Příkazy použité ke zjištění údajů zahrnovaly `hostnamectl`, `cat /etc/os-release`, `uname -r`, `lscpu`, `free -h`, `lsblk`, `ip -br link`, `ip -br addr`, `ip route`, `resolvectl dns eno1`, `resolvectl domain eno1`, `sudo ethtool eno1` a `df -h /`.
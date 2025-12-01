# Suricata IDS Lab — Nmap Attack Detection

Ce projet montre un mini laboratoire Blue Team avec Suricata en mode IDS sur Ubuntu (WSL) et des attaques générées avec Nmap.  
Objectif : détecter des scans réseau et analyser les alertes comme un analyste SOC.

---

## 🛠 Architecture du lab

- **Hôte** : Windows 11
- **Machine surveillée** : Ubuntu 24.04 (WSL) avec Suricata
- **Outil d’attaque** : Nmap (scan réseau)
- **Logs Suricata** : `/var/log/suricata/eve.json`

Suricata surveille l’interface `eth0` et enregistre les événements réseau au format JSON.

---

## 🔥 Attaques générées (Nmap)

```bash
# Scan SYN (reconnaissance discrète)
sudo nmap -sS <WSL_IP>

# Scan agressif (OS + services)
sudo nmap -A <WSL_IP>

# Scan complet de ports
sudo nmap -p- <WSL_IP>

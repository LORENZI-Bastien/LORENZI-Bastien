<h1 align="center">Bastien Lorenzi</h1>

<p align="center">
  <strong>Étudiant en 3<sup>e</sup> année de BUT Réseaux et Télécommunications · parcours cybersécurité</strong><br>
  Montbéliard · Technicien en alternance chez <strong>Scutum</strong>, à Rixheim
</p>

<p align="center">
  <a href="https://bastien-lorenzi.netlify.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-Visiter-a78bfa?style=for-the-badge&logo=netlify&logoColor=white"></a>
  <a href="mailto:bastienlorenzi70@gmail.com"><img alt="E-mail" src="https://img.shields.io/badge/E--mail-Me%20contacter-1a1526?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

---

### 👋 En bref

- 🎓 BUT Réseaux et Télécommunications, **parcours cybersécurité**, à Montbéliard
- 🛡️ Technicien en alternance chez **Scutum** (vidéosurveillance, contrôle d’accès, anti-intrusion, sécurité incendie, télésurveillance)
- 🎯 Après le BUT : entrer dans la vie active comme **technicien**. Mon alternance m’a confirmé que j’apprécie le terrain et le contact avec les clients.

### 🔧 Sur le terrain

`SAV` · `Installation de matériel` · `Configuration du système` · `Formation du client`

### 🧰 Outils et notions pratiqués

| Domaine | Outils |
|---|---|
| Réseaux | Adressage IP, VLAN, DHCP, SSH, NFS / Samba, Wireshark, Cisco |
| Cybersécurité | Stormshield, NAT / filtrage, Snort, Kali Linux, Nmap, Nessus, Metasploit, Burp Suite, Root-Me |
| Télécoms | Wi-Fi, antennes, VoIP, FreePBX, Linphone, GNU Radio |
| Systèmes & dev | Linux, Raspberry Pi, Docker / Compose, WSL2, Tailscale, Python / Flask, SQLite, Arduino / C++, HTML / CSS |

### 🏠 Mon homelab

Un homelab sobre en énergie, accessible uniquement par VPN, **sans aucun port ouvert sur la box** : tous les services tournent en conteneurs sur un Raspberry Pi 5 allumé 24 h/24. La tour de récupération qui les hébergeait au départ (avec une IA locale sur GPU) sert désormais de stockage et de sauvegarde : éteinte par défaut, le Pi la réveille par Wake-on-LAN.

| Machine | Rôle | Services |
|---|---|---|
| Raspberry Pi 5 (8 Go, SSD NVMe) · Raspberry Pi OS, Docker | Serveur unique, 24 h/24 | Vaultwarden, Radicale (CalDAV), Immich, AdGuard Home (DNS du réseau, DoH vers Quad9 et Cloudflare), n8n, Uptime Kuma (10 sondes HTTP, DNS et ping), Home Assistant, Homepage, point politique quotidien |
| Tour (Ryzen 5 1600, 16 Go, disques 2 To « Stockage » et 1 To « Sauvegarde ») · Windows 10 | Stockage et sauvegarde, éteinte par défaut | Aucun service : Docker, WSL et l’IA locale désinstallés ; réveillée par le Pi (Wake-on-LAN) |

- 🗳️ **Projets maison** : un récap du matin sur Discord, trois messages entre 7 h 45 et 8 h. Le [point politique quotidien](https://github.com/LORENZI-Bastien/portfolio/tree/main/outils/point-politique), un service Python sans dépendance sur le Pi, lit les données ouvertes de l’Assemblée nationale, du Sénat et de vie-publique et publie un résumé neutre des votes pensé pour le téléphone (10 tests unitaires) ; le point actu donne les 10 infos du jour, rédigées par une tâche d’IA planifiée et postées en cartes par webhook ; le résumé des mails, où n8n lit Gmail en lecture seule (OAuth limité à `gmail.readonly`) et poste l’expéditeur et l’objet des mails non lus
- 📈 **Projet lié** : un site Hypixel Bazaar sur Netlify (hors homelab) qui suit les prix du Bazaar avec l’API publique, et des fonctions planifiées toutes les 15 minutes qui envoient alertes de prix et rappels d’événements sur Discord
- 🔐 **Accès** : Tailscale (WireGuard) avec MagicDNS, `tailscale serve` comme reverse proxy et certificats Let’s Encrypt
- 🧱 **Sécurité** : ports des conteneurs liés à la machine locale, pare-feu hôte, SSH par clé, mises à jour automatiques, secrets hors du code, gestionnaire de mots de passe avec inscriptions fermées et double authentification, webhooks changés sans coupure
- 💾 **Continuité** : sauvegardes versionnées (rsync + dumps des bases) plutôt qu’un RAID, copies vérifiées par SHA256, disque « Sauvegarde » miroir du disque « Stockage ». Point faible actuel : la sauvegarde nocturne des données du Pi n’est pas encore en place
- 🚧 **En cours** : sauvegarde nocturne automatique (le Pi réveille la tour, qui récupère ses données par SSH avec rclone puis s’éteint)
- 🗺️ **Prévu** : boîtier 4 baies USB sur le Pi après Noël pour y remettre Jellyfin et Navidrome, ACL Tailscale, labo Kubernetes (k3s)

### 📂 Mes projets de BUT (SAÉ)

| SAÉ | Projet | Thème |
|---|---|---|
| 4.Cyber.01 | [Sécuriser un système d’information](https://github.com/LORENZI-Bastien/SAE-4.Cyber.01-Securiser-SI) | Pare-feu Stormshield, DMZ, Snort |
| 3.04 | [Découvrir le pentesting](https://github.com/LORENZI-Bastien/SAE-3.04-Pentesting) | Root-Me, Burp Suite, analyse de journaux |
| 2.4 | [Auditer un environnement de test](https://github.com/LORENZI-Bastien/SAE-2.4-Projet-integratif) | Kali, Nmap / Nessus, Metasploit |
| 2.3 | [Le ventilomètre](https://github.com/LORENZI-Bastien/SAE-2.3-Ventilometre) | Python / Flask, SQLite, API météo |
| 2.2 | [Mesurer un signal en téléphonie VoIP](https://github.com/LORENZI-Bastien/SAE-2.2-Mesure-de-signaux) | FreePBX, Linphone, GNU Radio |
| 2.1 | [Construire un réseau pour une petite structure](https://github.com/LORENZI-Bastien/SAE-2.1-Infrastructure-reseau) | DHCP, VLAN, SSH, Linux |
| 1.5 | [Robot suiveur de ligne](https://github.com/LORENZI-Bastien/SAE-1.5-Robot-suiveur-de-ligne) | Arduino, C++ |
| 1.4 | [Se présenter sur Internet](https://github.com/LORENZI-Bastien/SAE-1.4-Site-web) | HTML / CSS |
| 1.3 | [Découvrir un dispositif de transmission](https://github.com/LORENZI-Bastien/SAE-1.3-Dispositif-transmission) | Wi-Fi, antennes |
| 1.2 | [S’initier aux réseaux informatiques](https://github.com/LORENZI-Bastien/SAE-1.2-Reseaux-informatiques) | Wireshark, SSH, Nmap |
| 1.1 | [Hygiène numérique](https://github.com/LORENZI-Bastien/SAE-1.1-Hygiene-numerique) | Cisco Networking Basics |

### 🏐 En dehors du travail

**Handball** au HBC Lure Villers depuis l’âge de 9 ans · **Photographie** de paysages et de couchers de soleil · **Voyages** pour découvrir d’autres paysages et cultures.

---

<p align="center">
  📫 <a href="mailto:bastienlorenzi70@gmail.com">bastienlorenzi70@gmail.com</a> · 🌐 <a href="https://bastien-lorenzi.netlify.app/">Mon portfolio</a>
</p>

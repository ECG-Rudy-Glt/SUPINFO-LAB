# SUPINFO Lab — Liste du matériel

Ce document recense l'ensemble des équipements nécessaires à la mise en place du lab, avec pour chaque catégorie plusieurs modèles disponibles sur le marché, des alternatives reconditionnées, et les critères de sélection à retenir.

> Tous les prix indiqués sont des estimations basées sur le marché de l'occasion/reconditionné (juin 2026). Les prix du neuf sont fournis à titre de comparaison.

---

## Sommaire

1. [Serveur de virtualisation](#1-serveur-de-virtualisation)
2. [RAM serveur](#2-ram-serveur)
3. [Stockage serveur](#3-stockage-serveur)
4. [NAS](#4-nas)
5. [Disques NAS](#5-disques-nas)
6. [Firewall / Routeur (OPNsense)](#6-firewall--routeur-opnsense)
7. [Switch manageable](#7-switch-manageable)
8. [Rack et infrastructure physique](#8-rack-et-infrastructure-physique)
9. [Onduleur (UPS)](#9-onduleur-ups)
10. [Câblage et accessoires](#10-câblage-et-accessoires)
11. [Récapitulatif budgétaire](#11-récapitulatif-budgétaire)

---

## 1. Serveur de virtualisation

### Critères à retenir

- Minimum **128 Go de RAM** (256 Go idéal pour les usages multi-VMs)
- Processeur récent avec **virtualisation matérielle** (Intel VT-x / AMD-V)
- **2 slots réseau** minimum (gestion + production)
- **iDRAC / iLO / IPMI** pour l'administration hors-bande
- Format **1U ou 2U** pour rack standard

### Modèles recommandés (occasion / reconditionné)

| Modèle | CPU | RAM max | Stockage | Prix estimé | Notes |
|---|---|---|---|---|---|
| **Dell PowerEdge R730** | 2× Xeon E5-2600 v4 | 768 Go | 8× 2,5" ou 4× 3,5" | ~600–900 € | Excellent rapport qualité/prix, iDRAC natif |
| **Dell PowerEdge R740** | 2× Xeon Scalable Gold | 3 To | 8× 2,5" | ~900–1 400 € | Génération plus récente, meilleure efficacité |
| **HP ProLiant DL380 Gen9** | 2× Xeon E5-2600 v4 | 768 Go | 8× 2,5" | ~500–800 € | Très répandu, iLO fiable, bon support Linux |
| **HP ProLiant DL380 Gen10** | 2× Xeon Scalable | 3 To | 8× 2,5" | ~900–1 300 € | PCIe Gen3, NVMe natif |
| **Supermicro 2029U-TR4** | 2× Xeon Scalable | 6 To | 24× 2,5" NVMe | ~1 000–1 600 € | Dense en stockage, idéal Ceph/distributed |

### Alternative : serveur tour reconverti

| Modèle | CPU | RAM max | Prix estimé | Notes |
|---|---|---|---|---|
| **Lenovo ThinkStation P620** | Threadripper Pro | 2 To | ~800–1 200 € | Silencieux, très extensible, format tour |
| **Dell Precision 7920 Tower** | 2× Xeon Scalable | 3 To | ~700–1 100 € | Workstation reconvertie en serveur lab |

### Où trouver

| Plateforme | Lien | Type |
|---|---|---|
| eBay France — Dell PowerEdge R730 (occasion) | [Voir les annonces](https://www.ebay.fr/sch/i.html?_ssc=1&_nkw=dell+poweredge+r730) | Occasion |
| eBay France — R730 256 Go RAM | [Annonce directe](https://www.ebay.fr/itm/204789555722) | Occasion |
| eBay France — R730 XD 256 Go + H730p | [Annonce directe](https://www.ebay.fr/itm/144968027182) | Occasion |
| eBay France — HP ProLiant DL380 (occasion) | [Voir les annonces](https://www.ebay.fr/b/Serveurs-informatiques-HP-ProLiant-DL380/11211/bn_7115982080) | Occasion |
| LeBonCoin — Dell PowerEdge R730 | [Voir les annonces](https://www.leboncoin.fr/ck/ordinateurs/dell-poweredge-r730) | Occasion |
| LeBonCoin — HP ProLiant DL380 | [Voir les annonces](https://www.leboncoin.fr/ck/ordinateurs/proliant-dl380) | Occasion |
| eBay France — Dell PowerEdge R730 (neuf) | [Voir les annonces](https://www.ebay.fr/sch/i.html?_nkw=dell+poweredge+r730&LH_ItemCondition=1000) | Neuf |

---

## 2. RAM serveur

### Critères à retenir

- Obligatoirement **ECC (Error-Correcting Code)** sur les serveurs rack
- Type **DDR4 RDIMM** pour les serveurs récents
- Viser **256 Go minimum** (cible : 8× 32 Go)
- Acheter en lots de même référence pour éviter les incompatibilités

### Modèles recommandés

| Référence | Capacité | Type | Fréquence | Prix unitaire | Notes |
|---|---|---|---|---|---|
| **Samsung M393A4K40CB2** | 32 Go | DDR4 RDIMM ECC | 2666 MHz | ~25–35 € | Très répandu sur eBay/LBC, compatible Dell R730/R740 |
| **Micron MTA36ASF4G72PZ** | 32 Go | DDR4 RDIMM ECC | 2666 MHz | ~25–35 € | Équivalent Samsung, interchangeable |
| **SK Hynix HMA84GR7AFR4N** | 32 Go | DDR4 RDIMM ECC | 2666 MHz | ~25–35 € | Idem, disponible en grande quantité |
| **Samsung M393A8G40AB2** | 64 Go | DDR4 RDIMM ECC | 3200 MHz | ~60–90 € | Pour aller au-delà de 256 Go |

> **Conseil** : sur eBay ou LeBonCoin, des kits 8× 32 Go (= 256 Go) de serveur décommissionné se trouvent entre 200 et 280 €. Vérifier la compatibilité avec le QVL du serveur cible avant achat.

### Où trouver

| Plateforme | Lien | Type |
|---|---|---|
| eBay France — DDR4 32 Go par module (serveur) | [Voir les annonces](https://www.ebay.fr/b/Memoires-RAM-DDR4-SDRAM-pour-serveur-32-Go-par-module/11210/bn_7117205691) | Occasion |
| eBay France — RAM ECC serveur (toutes marques) | [Voir les annonces](https://www.ebay.fr/b/Memoires-RAM-ECC-pour-serveur/11210/bn_59944897) | Occasion |
| eBay France — Kit 128 Go (4× 32 Go) RDIMM ECC | [Annonce directe](https://www.ebay.fr/itm/156273514092) | Occasion |
| Amazon.fr — Samsung 32 Go DDR4-2666 RDIMM ECC (neuf) | [Voir le produit](https://www.amazon.fr/Samsung-32GB-DDR4-2666-PC4-21300V-R-RDIMM/dp/B08JCQKWSL) | Neuf |
| Amazon.fr — Micron MTA36ASF4G72PZ 32 Go ECC (neuf) | [Voir le produit](https://www.amazon.fr/M%C3%A9moire-Registered-2666MHz-PC4-21300-MTA36ASF4G72PZ-2G6/dp/B07G1VBHXM) | Neuf |
| LDLC — DDR4 ECC Registered (catalogue neuf) | [Voir le catalogue](https://www.ldlc.com/en/computing/components/pc-ram/c4703/+fv133-11608.html) | Neuf |

---

## 3. Stockage serveur

### 3.1 Stockage OS (système Proxmox)

Deux disques en RAID-1 suffisent pour le système. Des SSD SATA d'occasion sont parfaitement adaptés.

| Modèle | Capacité | Interface | Prix estimé | Notes |
|---|---|---|---|---|
| **Samsung 860 EVO** (occasion) | 500 Go | SATA SSD | ~25–40 € | Très fiable, largement disponible |
| **Crucial MX500** (occasion) | 500 Go | SATA SSD | ~20–35 € | Alternative solide |
| **Intel S4510** | 480 Go | SATA SSD datacenter | ~30–50 € | Conçu pour usage serveur 24/7 |

### 3.2 Stockage VMs (datastore principal)

Pour héberger les images de VMs, des SSD NVMe ou SAS offrent de meilleures performances.

| Modèle | Capacité | Interface | Prix estimé | Notes |
|---|---|---|---|---|
| **Samsung PM983** | 1,92 To | NVMe U.2 | ~80–130 € | SSD NVMe datacenter d'occasion, très performant |
| **Intel P4510** | 4 To | NVMe U.2 | ~100–180 € | Haute capacité, endurance datacenter |
| **Seagate Exos 15E900** | 900 Go | SAS 12G 15k | ~30–60 € | Bon compromis capacité/IOPS pour SAS |
| **WD Gold 2 To** | 2 To | SATA HDD | ~80–120 € | Option économique si NVMe non disponible |

---

## 4. NAS

### Critères à retenir

- **4 baies minimum** (extensible à 6 ou 8 de préférence)
- Support **RAID 5 ou 6**
- Port réseau **10 GbE** pour ne pas créer de goulot d'étranglement
- Compatible **iSCSI** et **NFS** pour l'intégration Proxmox
- Faible consommation en veille (allumé 24/7)

### Modèles recommandés

| Modèle | Baies | Réseau | CPU | RAM | Prix (neuf) | Notes |
|---|---|---|---|---|---|---|
| **Synology DS923+** | 4 | 1 GbE × 2 (+ carte 10 GbE optionnelle) | AMD Ryzen R1600 | 4 Go | ~500 € | Interface très aboutie, DSM très stable |
| **Synology DS1522+** | 5 | 1 GbE × 2 (+ carte 10 GbE optionnelle) | AMD Ryzen R1600 | 8 Go | ~700 € | 5 baies + 2 ports M.2 cache SSD |
| **QNAP TS-464** | 4 | 2,5 GbE × 2 | Intel Celeron N5095 | 8 Go | ~500 € | Bon rapport prix/perf, 2 M.2 NVMe intégrés |
| **QNAP TS-664** | 6 | 2,5 GbE × 2 | Intel Celeron N5095 | 8 Go | ~650 € | 6 baies + 2 M.2, plus évolutif |
| **Terramaster F4-424 Pro** | 4 | 10 GbE × 2 | Intel Core i3-N305 | 8 Go | ~550 € | 10 GbE natif pour le prix, très bon rapport |

### Alternative : TrueNAS sur matériel dédié (DIY)

| Composant | Modèle suggéré | Prix estimé |
|---|---|---|
| Carte mère | Supermicro X11SSH-F (avec IPMI) | ~80–120 € (occasion) |
| CPU | Intel Xeon E3-1220 v6 | ~30–50 € (occasion) |
| RAM | 16–32 Go ECC DDR4 | ~30–60 € (occasion) |
| Boîtier | Fractal Design Node 804 (8 baies) | ~60–90 € |
| **Total DIY** | — | **~200–320 €** |

> TrueNAS Scale est gratuit et très performant. La solution DIY revient moins cher mais demande plus de configuration. Recommandé uniquement si un admin est à l'aise avec FreeBSD/Linux.

### Où trouver

| Plateforme | Lien | Type |
|---|---|---|
| eBay France — Synology DS923+ | [Voir les annonces](https://www.ebay.fr/p/13063440402) | Neuf / occasion |
| LeBonCoin — NAS Synology (toutes références) | [Voir les annonces](https://www.leboncoin.fr/ck/accessoires_informatique/nas-synology) | Occasion |
| LeBonCoin — DS923+ annonce directe | [Voir l'annonce](https://www.leboncoin.fr/ad/accessoires_informatique/3071558770) | Occasion |
| Fnac — DS923+ neuf | [Voir le produit](https://www.fnac.com/Serveur-NAS-Synology-DiskStation-DS923-4-baies-4-Go-Noir/a17601751/w-4) | Neuf |
| Amazon.fr — Synology DS923+ neuf | [Voir le produit](https://www.amazon.fr/Synology-DS923-EMP-2-5p-DoubleCoeur/dp/B0BKPXZDCY) | Neuf |
| LDLC — Synology DS923+ neuf | [Voir le produit](https://www.ldlc.com/en/product/PB00532188.html) | Neuf |
| Amazon.fr — QNAP TS-464 neuf | [Voir le produit](https://www.amazon.fr/Qnap-TS-464-4G-Serveur-Stockage-Ethernet/dp/B0BB1KTZ4Y) | Neuf |
| Amazon.fr — Terramaster F4-424 Pro neuf | [Voir le produit](https://www.amazon.fr/TERRAMASTER-F4-424-Pro-NAS-Stockage/dp/B0CQY9L8GP) | Neuf |

---

## 5. Disques NAS

### Critères à retenir

- Disques **conçus pour NAS** (rotation 24/7, vibration compensée)
- Éviter les disques desktop (WD Blue, Seagate Barracuda) en usage continu
- Viser **4 To minimum** par baie pour avoir de la marge
- Acheter des disques de **même modèle et même lot** pour le RAID

### Modèles recommandés

| Modèle | Capacité | RPM | Prix estimé | Notes |
|---|---|---|---|---|
| **Seagate IronWolf ST4000VN006** | 4 To | 5400 | ~80–100 € | Référence NAS chez Seagate, garantie 3 ans |
| **WD Red Plus WD40EFPX** | 4 To | 5400 | ~80–100 € | CMR (non SMR), fiable pour RAID |
| **Seagate IronWolf ST8000VN004** | 8 To | 7200 | ~150–180 € | Si besoin de plus de capacité par baie |
| **WD Red Pro WD8003FFBX** | 8 To | 7200 | ~160–200 € | 7200 RPM, endurance renforcée |
| **Toshiba N300 HDWG440** | 4 To | 7200 | ~80–100 € | Alternative solide, bonne réputation |

> **Conseil** : avec 4 baies en RAID 5, 4× 4 To = 12 To utilisables. C'est largement suffisant pour stocker les images et snapshots du lab.

### Où trouver

| Plateforme | Lien | Type |
|---|---|---|
| Amazon.fr — Seagate IronWolf 4 To (ST4000VN006) | [Voir le produit](https://www.amazon.fr/Seagate-IronWolf-services-valables-ST4000VN006/dp/B09RMRKC9P) | Neuf |
| LDLC — Seagate IronWolf 4 To | [Voir le produit](https://www.ldlc.com/en/product/PB00494230.html) | Neuf |
| LDLC — Kit 4× Seagate IronWolf 4 To | [Voir le produit](https://www.ldlc.com/en/product/PB00597303.html) | Neuf (lot) |
| LeBonCoin — Disques NAS occasion | [Voir les annonces](https://www.leboncoin.fr/ck/ordinateurs/disque-nas) | Occasion |

---

## 6. Firewall / Routeur (OPNsense)

### Critères à retenir

- **4 ports réseau minimum** (WAN, LAN, VLANs)
- Processeur avec **AES-NI** pour le chiffrement VPN
- **Faible consommation** (allumé 24/7)
- **Passif ou très silencieux** (installation en salle de cours)
- Minimum **4 Go de RAM**, 8 Go recommandé pour les packages OPNsense

### Appliances dédiées

| Modèle | CPU | Ports | RAM | Stockage | Prix | Notes |
|---|---|---|---|---|---|---|
| **Protectli FW4B** | Intel Celeron J3160 | 4× Intel i211 | jusqu'à 16 Go | mSATA | ~200–250 € | Référence open source firmware, très stable sous OPNsense |
| **Protectli FW6B** | Intel Core i5-8250U | 6× Intel i211 | jusqu'à 32 Go | mSATA + M.2 | ~350–450 € | 6 ports, plus de puissance pour IDS/IPS |
| **Topton N5105** | Intel N5105 | 4× Intel i225 | jusqu'à 16 Go | M.2 NVMe | ~120–180 € | Excellent rapport qualité/prix, 2,5 GbE natif |
| **Topton N100** | Intel N100 | 4× Intel i226 | jusqu'à 16 Go | M.2 NVMe | ~130–190 € | CPU récent, très économe, 2,5 GbE |
| **Qotom Q555G6** | Intel Core i5-7200U | 6× Intel i211 | jusqu'à 32 Go | mSATA + 2,5" | ~200–280 € | 6 ports, format compact |

### Alternative : mini-PC reconverti

| Modèle | CPU | Notes | Prix estimé |
|---|---|---|---|
| **Lenovo ThinkCentre M720q** (occasion) | Intel Core i5-8500T | 1 port réseau natif + carte USB réseau ou PCIe | ~80–120 € |
| **HP EliteDesk 800 G4 Mini** (occasion) | Intel Core i5-8500T | Idem, bien supporté sous Linux | ~80–120 € |

> Pour un mini-PC à 1 seul port réseau, il faudra ajouter une **carte réseau USB 2,5 GbE** (~20–30 €) ou utiliser un adaptateur PCIe si le format le permet.

### Où trouver

| Plateforme | Lien | Type |
|---|---|---|
| Topton officiel — N100 4× 2,5 GbE (i226-V) | [Voir le produit](https://www.toptonpc.com/product/topton-4x2-5g-lan-firewall-mini-pc-intel-n100-top-version-i226-v-fanless-router-pc-proxmox-vpn-server-pfsense-opnsense-aes-ni-2/) | Neuf |
| Topton officiel — N100 / N150 comparatif | [Voir le produit](https://www.toptonpc.com/product/topton-new-intel-n150-n100-firewall-computer-j6412-n6210-soft-router-4x2-5g-i226-lan-industrial-fanless-mini-pc-pfsense-opnsense/) | Neuf |
| AliExpress — Topton N100/N150 4× 2,5 GbE (frais réduits) | [Voir le produit](https://fr.aliexpress.com/item/1005011654117599.html) | Neuf |
| KingnovyPC — Topton N100 4× LAN | [Voir le produit](https://www.kingnovypc.com/product/topton-intel-12th-gen-n100-fanless-mini-pc-4-lan-i226-v-2-5g-firewall-router-n5105-n6000-j4125-nvme-proxmox-mini-pfsense-box/) | Neuf |
| Protectli EU — FW4B neuf (officiel) | [Voir le produit](https://eu.protectli.com/product/fw4b/) | Neuf |
| Amazon.fr — Protectli FW4B 8 Go / 120 Go | [Voir le produit](https://www.amazon.fr/Protectli-Firewall-Appliance-Gigabit-Celeron/dp/B07G9NHRGQ) | Neuf |
| Protectli — FW4B recertifié (officiel) | [Voir le produit](https://recertified.protectli.com/products/fw4b) | Reconditionné |
| Guide — Quel mini-PC pour OPNsense / pfSense ? | [Lire l'article](https://blog.stephane-robert.info/docs/homelab/materiel/mini-pc-opnsense-pfsense/) | Guide |

---

## 7. Switch manageable

### Critères à retenir

- Support **802.1Q VLAN** obligatoire
- **Port SPAN/mirroring** pour capture Wireshark
- **24 ports minimum** (étudiants + serveurs + uplinks)
- Support **LACP (802.3ad)** pour agrégation de liens
- Idéalement **PoE** si des points d'accès WiFi sont envisagés

### Modèles recommandés

| Modèle | Ports | VLAN | SPAN | PoE | Prix | Notes |
|---|---|---|---|---|---|---|
| **TP-Link TL-SG3428** | 24× 1G + 4× SFP | ✓ | ✓ | ✗ | ~130–160 € | Excellent rapport qualité/prix pour lab |
| **TP-Link TL-SG3428XMP** | 24× 1G + 4× 10G SFP+ | ✓ | ✓ | ✓ PoE+ | ~250–300 € | Uplinks 10G, PoE si WiFi nécessaire |
| **Netgear GS324T** | 24× 1G + 2× SFP | ✓ | ✓ | ✗ | ~150–200 € | Interface claire, bon support |
| **Cisco SG350-28** | 24× 1G + 4× SFP | ✓ | ✓ | ✗ | ~150–250 € (occasion) | CLI Cisco-like, idéal pour apprendre |
| **Ubiquiti UniFi USW-24** | 24× 1G + 2× SFP | ✓ | ✓ | ✗ | ~200–250 € | Interface graphique très ergonomique, intégration UniFi |
| **MikroTik CRS326-24G-2S+** | 24× 1G + 2× 10G SFP+ | ✓ | ✓ | ✗ | ~150–200 € | RouterOS puissant, uplinks 10G, très utilisé en pro |

> **Recommandation pour le lab** : le **MikroTik CRS326** ou le **Cisco SG350** sont particulièrement intéressants car les étudiants pourront s'exercer sur des CLI proches du monde réel.

### Où trouver

| Plateforme | Lien | Type |
|---|---|---|
| eBay France — MikroTik CRS326-24G-2S+RM | [Annonce directe](https://www.ebay.fr/itm/173244254043) | Neuf / occasion |
| eBay France — MikroTik (toutes références) | [Voir les annonces](https://www.ebay.fr/sch/i.html?_sacat=10073&_ssc=1&_nkw=mikrotik) | Occasion |
| LeBonCoin — MikroTik | [Voir les annonces](https://www.leboncoin.fr/ck/accessoires_informatique/mikrotik) | Occasion |
| Amazon.fr — MikroTik CRS326-24G-2S+RM (neuf) | [Voir le produit](https://www.amazon.fr/Cloud-Router-Switch-326-24G-2S-RM/dp/B0747TBTDX) | Neuf |
| Amazon.fr — TP-Link TL-SG3428 (neuf) | [Voir le produit](https://www.amazon.fr/TP-Link-Jetstream-Commutateur-g%C3%A9r%C3%A9-Ports/dp/B08MH7LN99) | Neuf |
| LDLC — TP-Link SG3428X 10G (neuf) | [Voir le produit](https://www.ldlc.com/en/product/PB00651759.html) | Neuf |

---

## 8. Rack et infrastructure physique

### Critères à retenir

- **9U à 12U** suffisent pour ce lab (serveur 2U + NAS 1U + switch 1U + firewall + patch panel + espace)
- Vérifier si Ionis/le campus dispose déjà d'un rack ou d'une baie de brassage
- Préférer un rack **fermé à clé** si la salle n'est pas sécurisée

### Modèles recommandés

| Modèle | Taille | Type | Prix | Notes |
|---|---|---|---|---|
| **StarTech RK1236BKF** | 12U | Rack fermé sur roulettes | ~250–300 € | Compact, bonne finition, roulettes pratiques |
| **APC AR3104** | 24U | Rack fermé (NetShelter SX) | ~400–600 € (occasion) | Référence datacenter, très solide |
| **Digitus DN-19 09U** | 9U | Rack mural | ~100–150 € | Fixation murale, idéal si l'espace est limité |
| **Rack mural 12U générique** | 12U | Rack mural | ~80–120 € | Économique, suffisant pour démarrer |

### Panneau de brassage (patch panel)

| Modèle | Ports | Prix | Notes |
|---|---|---|---|
| **Goobay 96345** | 24 ports Cat6 | ~30–40 € | Basique et fonctionnel |
| **Telegärtner J02002A0016** | 24 ports Cat6 | ~50–70 € | Qualité professionnelle |

---

## 9. Onduleur (UPS)

### Critères à retenir

- Autonomie suffisante pour **arrêt propre des VMs** (5–10 minutes minimum)
- **Communication USB ou réseau** pour déclencher l'arrêt automatique via NUT ou apcupsd
- Puissance : serveur (~300 W) + NAS (~30 W) + switch (~20 W) = **~400–450 W minimum**
- Viser **1000–1500 VA** pour avoir de la marge

### Modèles recommandés

| Modèle | Puissance | Autonomie estimée | Communication | Prix | Notes |
|---|---|---|---|---|---|
| **APC Back-UPS BX1500MI** | 1500 VA / 900 W | ~8–12 min à 450 W | USB | ~150–180 € | Référence grand public, très bien supporté sous Linux |
| **APC Smart-UPS SMT1500IC** | 1500 VA / 1000 W | ~10–15 min à 450 W | USB + réseau | ~250–400 € (occasion) | Qualité pro, monitoring réseau natif |
| **Eaton 5E 1500 USB** | 1500 VA / 900 W | ~8–10 min à 450 W | USB | ~130–160 € | Alternative économique fiable |
| **CyberPower CP1500EPFCLCD** | 1500 VA / 900 W | ~10 min à 450 W | USB | ~150–180 € | Écran LCD, forme sinus pur, bon rapport qualité/prix |

> **Important** : configurer NUT (Network UPS Tools) sur Proxmox pour déclencher l'arrêt automatique des VMs en cas de coupure prolongée.

### Où trouver

| Plateforme | Lien | Type |
|---|---|---|
| eBay France — APC Smart-UPS 1500 rack (SMT1500RMI2U) | [Voir les annonces](https://www.ebay.fr/p/133943213) | Occasion |
| eBay France — APC Smart-UPS 1500 tour (SMT1500I) | [Voir les annonces](https://www.ebay.fr/p/133920827) | Occasion |
| LeBonCoin — Onduleur APC | [Voir les annonces](https://www.leboncoin.fr/ck/ordinateurs/onduleur-apc) | Occasion |
| LeBonCoin — APC UPS | [Voir les annonces](https://www.leboncoin.fr/ck/ordinateurs/apc-ups) | Occasion |
| LDLC — APC Back-UPS Pro 1500VA (neuf) | [Voir le produit](https://www.ldlc.com/en/product/PB00108648.html) | Neuf |
| Amazon.fr — APC BX1600MI-FR 1600VA (neuf) | [Voir le produit](https://www.amazon.fr/Onduleur-APC-Back-UPS-1600VA/dp/B08GM54266) | Neuf |

---

## 10. Câblage et accessoires

### Câbles réseau

| Article | Quantité suggérée | Prix unitaire | Notes |
|---|---|---|---|
| Câble RJ45 Cat6 0,5 m (brassage) | 10 | ~2–4 € | Connexions patch panel → switch |
| Câble RJ45 Cat6 1 m | 5 | ~3–5 € | Serveur → switch |
| Câble RJ45 Cat6 2 m | 5 | ~4–6 € | NAS, firewall |
| Câble RJ45 Cat6 5 m | 3 | ~6–10 € | Cas de longue distance |
| Câble SFP DAC 1 m (si 10G) | 2 | ~8–15 € | Liaison serveur ↔ switch 10G |

### Alimentation et divers

| Article | Prix estimé | Notes |
|---|---|---|
| Câbles d'alimentation IEC C13 (lot) | ~15–25 € | Serveur → multiprise rack ou UPS |
| Multiprise rack 1U (PDU) | ~30–60 € | Gestion propre des alimentations en rack |
| Organisateur de câbles 1U | ~15–30 € | Maintien propre du câblage |
| Attaches câbles velcro (lot) | ~5–10 € | Organisation interne du rack |
| Étiquettes réseau (lot) | ~10–15 € | Identification des ports et câbles |

---

## 11. Récapitulatif budgétaire

### Budget minimal (démarrage rapide)

| Poste | Modèle retenu | Prix estimé |
|---|---|---|
| Serveur | Dell PowerEdge R730 (occasion) | ~700 € |
| RAM (256 Go) | 8× 32 Go DDR4 ECC Samsung (occasion) | ~240 € |
| Stockage OS | 2× Samsung 860 EVO 500 Go | ~60 € |
| Stockage VMs | 1× Samsung PM983 1,92 To NVMe | ~100 € |
| NAS | Synology DS923+ | ~500 € |
| Disques NAS | 4× Seagate IronWolf 4 To | ~360 € |
| Firewall | Topton N100 | ~150 € |
| Switch | TP-Link TL-SG3428 | ~140 € |
| Rack | Rack mural 12U générique | ~100 € |
| Onduleur | APC Back-UPS BX1500MI | ~160 € |
| Câblage & accessoires | — | ~80 € |
| **Total minimal** | | **~2 590 €** |

### Budget optimisé (performances accrues)

| Poste | Modèle retenu | Prix estimé |
|---|---|---|
| Serveur | Dell PowerEdge R740 (occasion) | ~1 100 € |
| RAM (256 Go) | 8× 32 Go DDR4 ECC | ~260 € |
| Stockage OS | 2× Intel S4510 480 Go | ~80 € |
| Stockage VMs | 2× Intel P4510 4 To NVMe | ~320 € |
| NAS | Terramaster F4-424 Pro (10 GbE natif) | ~550 € |
| Disques NAS | 4× WD Red Pro 8 To | ~680 € |
| Firewall | Protectli FW4B | ~230 € |
| Switch | MikroTik CRS326-24G-2S+ | ~180 € |
| Rack | StarTech RK1236BKF 12U | ~280 € |
| Onduleur | APC Smart-UPS SMT1500IC (occasion) | ~300 € |
| Câblage & accessoires | — | ~120 € |
| **Total optimisé** | | **~4 100 €** |

> Le **budget minimal** est suffisant pour couvrir l'ensemble des cas d'usage du lab. Le **budget optimisé** offre plus de performances, de stockage et d'évolutivité pour les années suivantes.

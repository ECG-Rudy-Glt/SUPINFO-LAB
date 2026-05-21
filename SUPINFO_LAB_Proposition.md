/\*

- Filename: c:\Users\gault\Documents\supinfo code\SUPINFO-LAB\SUPINFO_LAB_Proposition.md
- Path: c:\Users\gault\Documents\supinfo code\SUPINFO-LAB
- Created Date: Thursday, May 21st 2026, 3:53:34 pm
- Author: GAULT Rudy
-
- Copyright (c) 2026 Cloud Temple
  \*/

# SUPINFO Lab Collaboratif Proposition de projet

## Sommaire

1. [But du projet](#but-du-projet)
2. [Pourquoi ce projet est utile](#pourquoi-ce-projet-est-utile)
   - [Ce qui existe ailleurs](#ce-qui-existe-ailleurs)
3. [Cas d'usage](#cas-dusage)
4. [Priorisation des cas d'usage](#priorisation-des-cas-dusage)
   - [Matrice de priorisation](#matrice-de-priorisation)
   - [Logique de déploiement par phase](#logique-de-déploiement-par-phase)
5. [Modules concernés](#modules-concernés)
6. [Pour quels étudiants](#pour-quels-étudiants)
7. [Technologies open source utilisées](#technologies-open-source-utilisées)
8. [Modèle communautaire et gouvernance](#modèle-communautaire-et-gouvernance)
   - [Règles d'usage et bon sens](#règles-dusage-et-bon-sens)
9. [Matériel](#matériel)
   - [Budget estimé](#budget-estimé)
10. [Annexe Documentation officielle](#annexe--documentation-officielle)
11. [Calendrier souhaité](#calendrier-souhaité)
12. [Contact et disponibilité](#contact-et-disponibilité)

---

## But du projet

Mettre en place un **lab informatique collaboratif sur le campus de Tours**, destiné aux étudiants de 3e, 4e et 5e année. L'objectif serait de fournir une infrastructure physique et logicielle permettant aux étudiants de pratiquer de manière concrète : monter une installation de A à Z, tester, casser, reconstruire, sans aucune contrainte matérielle.

---

## Pourquoi ce projet est utile

Beaucoup d'étudiants Supinfo n'ont pas les moyens d'acquérir des machines suffisamment puissantes pour suivre les cours qui demandent de la virtualisation, du réseau ou de la sécurité. Cela crée une inégalité directe dans les apprentissages, certains suivant les cours théoriquement sans jamais pouvoir pratiquer.

Par ailleurs :

- Certains étudiants n'ont pas d'alternance ou travaillent sur des sujets peu techniques pour leur mémoire de 5e année.
- Les cours actuels manquent de mise en situation réelle sur l'architecture, le réseau et le fonctionnement bas niveau des systèmes.
- Les professeurs n'ont pas d'environnement dédié pour faire des démonstrations live.

Ce lab répondrait à l'ensemble de ces problèmes en offrant une ressource partagée, accessible, et évolutive.

### Ce qui existe ailleurs

Des écoles comparables ont déjà franchi ce pas. **Epitech** dispose de labs physiques sur ses campus permettant aux étudiants de travailler sur du matériel réel tout au long de leur cursus. **Supinfo Paris** bénéficie également d'une infrastructure lab dédiée, inaccessible aux campus de province comme Tours.

---

## Cas d'usage

- **Virtualisation à la volée** : les étudiants pourraient lancer des machines virtuelles sans dépendre de leur propre matériel (Proxmox).
- **Infrastructure as Code** : déploiements Terraform et Ansible sur une infra réelle, sans passer par un cloud payant.
- **Kubernetes en conditions réelles** : cluster K3s disponible pour les cours de microservices et cloud.
- **Labs de sécurité éphémères** : environnements isolés et jetables pour les étudiants en Cyber (audits, pentests, CTF). Ces labs pourraient être provisionnés via **Ludus**, un outil open source conçu spécifiquement pour créer des environnements de lab cyber automatisés et reproductibles sur Proxmox.
- **Durcissement Linux** : mise en pratique des bonnes pratiques de sécurité système configuration des permissions, gestion des services, pare-feu local (iptables/nftables), politique de mots de passe, audit avec des outils comme Lynis ou OpenSCAP. Le lab offrirait un environnement réel pour appliquer et valider ces configurations sans risque.
- **Observabilité** : mise en place de stacks de monitoring, logging et alerting sur une vraie infrastructure.
- **Démonstrations professeurs en conditions réelles** : les enseignants auraient accès à un environnement dédié pour illustrer les cours en direct déploiement d'un cluster, configuration réseau, scénario de sécurité sur une infrastructure qui se comporterait exactement comme en entreprise, et non sur une simulation ou un émulateur.
- **Projets de fin d'études** : support pour les mémoires de 5e année nécessitant une infrastructure (Harbor, ArgoCD, Cosign, Kyverno…). Les étudiants sans alternance technique pourraient baser leur mémoire sur un projet monté dans le lab (déploiement d'une infra zéro-trust, mise en place d'un SOC miniature, etc.).
- **Active Directory lab** : domaine Windows déployé sur Proxmox pour pratiquer les attaques et défenses (Kerberoasting, Pass-the-Hash, BloodHound) compétences très recherchées en entreprise et en Cyber.
- **SIEM maison** : stack Wazuh ou ELK pour ingérer des logs du lab, créer des règles de détection et s'initier à la supervision sécurité.
- **Honeypot** : déploiement d'un Cowrie ou T-Pot exposé pour observer de vraies tentatives d'attaque et analyser les comportements malveillants dans un cadre contrôlé.
- **Pipeline CI/CD complet** : Gitea (self-hosted) + Woodpecker CI + Harbor + ArgoCD les étudiants disposeraient d'un workflow GitOps de bout en bout, de la PR au déploiement en production.
- **Templates de VMs préconfigurées par cours** : chaque module disposerait d'une image Proxmox prête à cloner. Les étudiants démarreraient directement sans setup, les professeurs gagneraient du temps en cours.
- **Capture et analyse de trafic réseau** : port SPAN sur le switch pour faire du Wireshark sur du trafic réel dans un environnement maîtrisé idéal pour les cours réseau et sécurité.
- **BGP et routage avancé** : simulation d'AS (systèmes autonomes) avec des VMs pour les cours réseau de 4e/5e année.
- **Entraînement aux certifications** : environnement dédié pour préparer les certifications CKA (Kubernetes), LPIC (Linux) ou CompTIA Security+.
- **Documentation centralisée (BookStack)** : wiki interne self-hosted pour documenter l'ensemble du lab, liée à Gitea.

---

## Priorisation des cas d'usage

Tous les cas d'usage ne se valent pas au moment du lancement. Cette section évalue chacun selon deux critères :

- **Impact pédagogique** : combien d'étudiants en bénéficient directement, et à quel point le lab est indispensable pour pratiquer ce sujet.
- **Effort d'implémentation** : temps et complexité nécessaires pour rendre l'usage opérationnel.

### Matrice de priorisation

| Cas d'usage                                                   | Années concernées | Impact pédagogique                                                                                               | Effort d'implémentation                              | Priorité           |
| ------------------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------ |
| Virtualisation à la volée (Proxmox)                           | 3e, 4e, 5e        | Très élevé socle de tout le reste, couvre les cours de virtualisation Linux **et** Windows (Server, AD, Hyper-V) | Faible c'est le cœur du lab                          | **P1 Fondation**   |
| Templates de VMs préconfigurées par cours                     | 3e, 4e, 5e        | Élevé réduit le temps perdu en setup                                                                             | Moyen nécessite Packer et une convention de nommage  | **P1 Fondation**   |
| Démonstrations professeurs en conditions réelles              | 3e, 4e, 5e        | Élevé bénéficie à toutes les promos sans effort étudiant                                                         | Faible réseau dédié + accès professeur               | **P1 Fondation**   |
| Infrastructure as Code (Terraform + Ansible)                  | 4e, 5e            | Très élevé cours directement impactés                                                                            | Moyen nécessite une cible déployable                 | **P1 Fondation**   |
| Kubernetes en conditions réelles (K3s)                        | 4e, 5e            | Très élevé cours Kubernetes et microservices                                                                     | Moyen cluster K3s sur Proxmox                        | **P1 Fondation**   |
| Observabilité (stack monitoring/logging)                      | 4e, 5e            | Élevé cours Observabilité directement couvert                                                                    | Moyen Prometheus + Grafana ou Loki                   | **P2 Court terme** |
| Pipeline CI/CD complet (Gitea + Woodpecker + Harbor + ArgoCD) | 4e, 5e            | Élevé couvre IaC, GitOps, microservices                                                                          | Élevé plusieurs composants à intégrer                | **P2 Court terme** |
| Durcissement Linux                                            | 3e, 4e            | Élevé pratique immédiate sur VMs dédiées                                                                         | Faible VMs Linux + outils d'audit                    | **P2 Court terme** |
| Capture et analyse de trafic réseau (Wireshark)               | 3e, 4e            | Élevé cours réseau et sécurité                                                                                   | Moyen port SPAN à configurer sur le switch           | **P2 Court terme** |
| Labs de sécurité éphémères (Ludus)                            | 4e, 5e            | Élevé cyber, CTF, pentests                                                                                       | Élevé dépend d'une bonne maîtrise de Proxmox + Ludus | **P3 Moyen terme** |
| Active Directory lab (attaque / défense)                      | 4e, 5e            | Élevé très recherché en Cyber                                                                                    | Élevé licences Windows + configuration AD            | **P3 Moyen terme** |
| SIEM maison (Wazuh / ELK)                                     | 5e                | Élevé supervision sécurité, détection                                                                            | Élevé ingestion de logs, tuning des règles           | **P3 Moyen terme** |
| BGP et routage avancé                                         | 4e, 5e            | Moyen cours réseau avancé                                                                                        | Moyen VMs de routage à configurer                    | **P3 Moyen terme** |
| Entraînement aux certifications (CKA, LPIC, Security+)        | 4e, 5e            | Moyen bénéfice individuel                                                                                        | Faible environnement déjà couvert par d'autres P1/P2 | **P3 Moyen terme** |
| Honeypot (Cowrie / T-Pot)                                     | 5e                | Moyen pédagogique mais niche                                                                                     | Moyen exposition réseau à maîtriser                  | **P4 Long terme**  |
| Projets de fin d'études (mémoires 5e)                         | 5e                | Élevé mais ponctuel                                                                                              | Variable selon le projet                             | **P4 Long terme**  |

---

### Logique de déploiement par phase

**Phase 1 Fondation**
Proxmox opérationnel, réseau segmenté (VLANs + OPNsense), premiers templates de VMs, accès professeurs. Ce serait le prérequis de tout le reste.

**Phase 2 Court terme**
Cluster K3s, stack IaC (Terraform + Ansible), observabilité, pipeline CI/CD, Wireshark. Le lab deviendrait utilisable pour la majorité des cours de 4e et 5e année.

**Phase 3 Moyen terme**
Labs cyber (Ludus + AD), SIEM, BGP. Les cas d'usage avancés seraient déployés progressivement par les administrateurs du lab.

**Phase 4 Au fil de l'eau**
Honeypots, projets mémoires spécifiques. Ces usages seraient activés à la demande, selon les projets en cours et la disponibilité des contributeurs.

---

## Modules concernés

| Module                             | Apport du lab                                            |
| ---------------------------------- | -------------------------------------------------------- |
| Kubernetes                         | Cluster K3s dédié, mise en condition réelle              |
| Développement d'architecture Cloud | Environnement de déploiement sans coût cloud             |
| Développement Microservices        | Infrastructure pour tester des architectures distribuées |
| Observabilité                      | Stack monitoring/logging sur infra physique              |
| Infrastructure as Code             | Terraform et Ansible sur des machines réelles            |
| Virtualisation                     | Proxmox pour les cours réseau et système                 |
| Audit sécurité / Cybersécurité     | Labs éphémères (Ludus), Active Directory, SIEM, Honeypot |
| Réseau avancé                      | BGP, routage inter-VLAN, capture de trafic Wireshark     |
| Préparation certifications         | CKA, LPIC, CompTIA Security+                             |

---

## Pour quels étudiants

- **3e année** : premiers pas en virtualisation, Linux, réseau.
- **4e année** : infrastructure, cloud, microservices, IaC.
- **5e année** : projets de fin d'études, sécurité avancée, support du lab.

---

## Technologies open source utilisées

Le projet reposerait intégralement sur des technologies open source, gratuites et largement utilisées en entreprise :

- **Proxmox** — hyperviseur pour la virtualisation
- **K3s** — distribution Kubernetes légère
- **Terraform** — Infrastructure as Code
- **Ansible** — automatisation de configuration
- **Harbor** — registry de conteneurs
- **OPNsense** — pare-feu/routeur avec gestion des VLANs, DNS, règles de filtrage
- **Tailscale** — VPN mesh pour la communication interne entre les nœuds du lab (pas obligatoire)
- **Packer** — création d'images de machines
- **ArgoCD** — déploiement GitOps
- **Cosign / Kyverno** — sécurité et politiques d'admission dans Kubernetes
- **Ludus** — orchestration de labs cyber éphémères sur Proxmox (environnements AD, pentests, CTF)
- **Lynis / OpenSCAP** — audit et durcissement de systèmes Linux
- **Wazuh / ELK** — SIEM pour la détection d'intrusion et la supervision sécurité
- **Cowrie / T-Pot** — honeypots pour l'observation d'attaques réelles
- **Gitea + Woodpecker CI** — forge Git et CI/CD self-hosted
- **Forgejo** — fork de Gitea, alternative proposée à Gitea + Woodpecker CI
- **BloodHound** — cartographie et analyse des chemins d'attaque Active Directory
- **Authentik** — IdP open source self-hosted, SSO central pour tous les services du lab
- **BookStack** — wiki interne self-hosted pour la documentation du lab (runbooks, guides par module, procédures d'administration)
- **Falco** — sécurité runtime sur les hôtes, conteneurs et Kubernetes, intégrable avec Wazuh

---

## Modèle communautaire et gouvernance

Le lab fonctionnerait sur un modèle **communautaire et bénévole** :

- **Administrateur principal (5e année)** : responsable de l'architecture, de la mise en place initiale et de la montée en compétence des nouveaux membres. Il assurerait la continuité du projet avant son départ.
- **Administrateur junior (4e année)** : accompagnerait le 5e année, monterait en compétences tout au long de l'année, et prendrait le relais l'année suivante pour assurer la pérennité du lab.
- **Contributeurs volontaires** : tout étudiant pourrait contribuer, proposer de nouveaux cas d'usage, documenter, ou aider à la maintenance.

Ce modèle garantirait une **transmission des connaissances d'une promotion à l'autre**, sans dépendance à une personne unique.

### Règles d'usage et bon sens

Le lab serait une ressource partagée et de confiance. Son bon fonctionnement reposerait sur le respect de quelques règles fondamentales :

- L'accès au lab serait **réservé à l'infrastructure de l'école** aucun accès externe ne serait prévu. Le lab ne serait utilisable que depuis le réseau du campus, ce qui garantirait un cadre maîtrisé et éviterait tout mésusage depuis l'extérieur.
- Les utilisateurs s'engageraient à **ne pas perturber les environnements des autres**, à ne pas consommer abusivement les ressources, et à signaler tout incident.
- **Les administrateurs seraient libres de révoquer l'accès** de tout utilisateur en cas de comportement inapproprié, d'abus ou de non-respect des règles sans justification obligatoire. Le lab étant communautaire et bénévole, le maintien d'un environnement sain primerait sur tout.

---

## Matériel

### Serveur de virtualisation

- **Serveur d'occasion** (ex. Dell PowerEdge ou équivalent) — ~1 600 €
- 256 Go de RAM
- Permettrait de provisionner des machines virtuelles à la volée, segmenter les environnements par étudiant ou par cours

### Stockage

- **NAS 4 baies** — ~500 €
- Stockage centralisé pour les images, sauvegardes et snapshots

### Réseau et infrastructure physique

L'infrastructure réseau est un composant central du lab. Elle reposerait sur des solutions open source professionnelles :

- **OPNsense** (pare-feu / routeur) — installé sur un mini-PC dédié (ex. Topton N150 ou appliance Protectli). Gérerait le filtrage, le NAT, les règles inter-VLAN et la sécurité périmétrique.
- **VLANs** — segmentation du réseau par usage : VLAN étudiant, VLAN administration, VLAN lab cyber isolé, VLAN professseur. Chaque environnement serait cloisonné pour éviter les interférences et reproduire une architecture d'entreprise réelle.
- **DNS interne** — résolution de noms pour les services du lab (via Unbound intégré à OPNsense ou Pi-hole), permettant d'accéder aux ressources par nom plutôt que par IP.
- **Switch manageable** — support des VLANs 802.1Q, indispensable pour la segmentation réseau.
- **Rack / baie de brassage + onduleur + câbles** _(à vérifier si Ionis en dispose déjà, ce qui réduirait le coût)_

### Budget estimé

| Élément                    | Coût estimé                            |
| -------------------------- | -------------------------------------- |
| Serveur (occasion)         | ~1 600 €                               |
| NAS 4 baies                | ~500 €                                 |
| Switch + mini-PC/appliance | ~200 €                                 |
| Rack, onduleur, câbles     | ~200 € _(potentiellement 0 si fourni)_ |
| **Total estimé**           | **~2 500 €**                           |

> Nous pensons qu'une infrastructure reconditionnée ou d'occasion est la meilleure approche dans le contexte actuel. Au vu des prix du matériel informatique et de la RAM en ce moment, acheter du matériel neuf n'apporterait pas de valeur supplémentaire significative pour un usage académique. Un serveur reconditionné de génération récente offrirait des performances largement suffisantes, pour un coût deux à trois fois inférieur.

### Budget Annuel

| Élément                                  | Coût estimé                                    |
| ---------------------------------------- | ---------------------------------------------- |
| Maintance (Disque Cassé, câbles, etc...) | ~ (Peut-être mettre un budget fix par an ? ) € |
| Électricité                              | ~ ??? €                                        |
| **Total estimé**                         | **~??? €**                                     |

---

## Annexe Documentation officielle

### Virtualisation & Infrastructure

| Outil      | Documentation                                  |
| ---------- | ---------------------------------------------- |
| Proxmox VE | https://pve.proxmox.com/wiki/Main_Page         |
| Ludus      | https://docs.ludus.cloud                       |
| Packer     | https://developer.hashicorp.com/packer/docs    |
| Terraform  | https://developer.hashicorp.com/terraform/docs |
| Ansible    | https://docs.ansible.com                       |

### Kubernetes & Cloud natif

| Outil   | Documentation                             |
| ------- | ----------------------------------------- |
| K3s     | https://docs.k3s.io                       |
| ArgoCD  | https://argo-cd.readthedocs.io            |
| Harbor  | https://goharbor.io/docs                  |
| Cosign  | https://docs.sigstore.dev/cosign/overview |
| Kyverno | https://kyverno.io/docs                   |

### CI/CD & Dev

| Outil         | Documentation                    |
| ------------- | -------------------------------- |
| Gitea         | https://docs.gitea.com           |
| Woodpecker CI | https://woodpecker-ci.org/docs   |
| Forgejo       | https://forgejo.org/docs/latest/ |

### Documentation interne

| Outil     | Documentation                       |
| --------- | ----------------------------------- |
| BookStack | https://www.bookstackapp.com/docs   |

### Réseau & Sécurité périmétrique

| Outil     | Documentation                  |
| --------- | ------------------------------ |
| OPNsense  | https://docs.opnsense.org      |
| Tailscale | https://tailscale.com/kb       |
| Wireshark | https://www.wireshark.org/docs |

### Sécurité & Audit

| Outil      | Documentation                                     |
| ---------- | ------------------------------------------------- |
| Wazuh      | https://documentation.wazuh.com                   |
| ELK Stack  | https://www.elastic.co/guide/index.html           |
| Cowrie     | https://cowrie.readthedocs.io                     |
| T-Pot      | https://github.com/telekom-security/tpotce        |
| BloodHound | https://bloodhound.readthedocs.io                 |
| Lynis      | https://cisofy.com/documentation/lynis            |
| OpenSCAP   | https://www.open-scap.org/resources/documentation |
| Authentik  | https://docs.goauthentik.io/                      |
| Falco      | https://falco.org/docs/                           |

### Certifications (ressources officielles)

| Certification                            | Lien                                                                                      |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| CKA (Certified Kubernetes Administrator) | https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka |
| LPIC-1 / LPIC-2                          | https://www.lpi.org/our-certifications/lpic-1-overview                                    |
| CompTIA Security+                        | https://www.comptia.org/certifications/security                                           |

---

## Calendrier souhaité

- **Avant fin de l'été** : acquisition du matériel
- **Rentrée de septembre** : installation et mise en place du lab
- **Octobre – mars** : utilisation active, montée en compétences des 4e et 5e années
- **Mars** : passation entre le 5e année sortant et le 4e année qui prend le relais

---

## Contact et disponibilité

Cette proposition est ouverte à la discussion. Si des points méritent d'être approfondis, clarifiés ou ajustés, je reste entièrement disponible pour en échanger de vive voix que ce soit pour présenter le projet plus en dé, répondre à des questions sur les choix techniques, ou adapter la proposition aux contraintes de l'école.

Ce document a été rédigé de manière collaborative. Plusieurs étudiants de la promotion se sont montrés favorables au projet et ont contribué à sa construction. Le taux d'investissement réel de chacun reste à définir, mais l'intérêt collectif est présent et constitue une base solide pour lancer la démarche.

**Rudy Gault** gault.rudy@gmail.com

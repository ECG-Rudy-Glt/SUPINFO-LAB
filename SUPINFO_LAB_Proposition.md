# SUPINFO Lab Collaboratif — Proposition de projet

## But du projet

Mettre en place un **lab informatique collaboratif sur le campus de Tours**, destiné aux étudiants de 3e, 4e et 5e année. L'objectif est de fournir une infrastructure physique et logicielle permettant aux étudiants de pratiquer de manière concrète : monter une installation de A à Z, tester, casser, reconstruire, sans aucune contrainte matérielle.

---

## Pourquoi ce projet est utile

Beaucoup d'étudiants Supinfo n'ont pas les moyens d'acquérir des machines suffisamment puissantes pour suivre les cours qui demandent de la virtualisation, du réseau ou de la sécurité. Cela crée une inégalité directe dans les apprentissages, certains suivant les cours théoriquement sans jamais pouvoir pratiquer.

Par ailleurs :

- Certains étudiants n'ont pas d'alternance ou travaillent sur des sujets peu techniques pour leur mémoire de 5e année.
- Les cours actuels manquent de mise en situation réelle sur l'architecture, le réseau et le fonctionnement bas niveau des systèmes.
- Les professeurs n'ont pas d'environnement dédié pour faire des démonstrations live.

Ce lab répond à l'ensemble de ces problèmes en offrant une ressource partagée, accessible, et évolutive.

---

## Cas d'usage

- **Virtualisation à la volée** : les étudiants peuvent lancer des machines virtuelles sans dépendre de leur propre matériel (Proxmox).
- **Infrastructure as Code** : déploiements Terraform et Ansible sur une infra réelle, sans passer par un cloud payant.
- **Kubernetes en conditions réelles** : cluster K3s disponible pour les cours de microservices et cloud.
- **Labs de sécurité éphémères** : environnements isolés et jetables pour les étudiants en Cyber (audits, pentests, CTF). Ces labs peuvent être provisionnés via **Ludus**, un outil open source conçu spécifiquement pour créer des environnements de lab cyber automatisés et reproductibles sur Proxmox.
- **Durcissement Linux** : mise en pratique des bonnes pratiques de sécurité système — configuration des permissions, gestion des services, pare-feu local (iptables/nftables), politique de mots de passe, audit avec des outils comme Lynis ou OpenSCAP. Le lab offre un environnement réel pour appliquer et valider ces configurations sans risque.
- **Observabilité** : mise en place de stacks de monitoring, logging et alerting sur une vraie infrastructure.
- **Démonstrations professeurs en conditions réelles** : les enseignants ont accès à un environnement dédié pour illustrer les cours en direct — déploiement d'un cluster, configuration réseau, scénario de sécurité — sur une infrastructure qui se comporte exactement comme en entreprise, et non sur une simulation ou un émulateur.
- **Projets de fin d'études** : support pour les mémoires de 5e année nécessitant une infrastructure (Harbor, ArgoCD, Cosign, Kyverno…). Les étudiants sans alternance technique peuvent baser leur mémoire sur un projet monté dans le lab (déploiement d'une infra zéro-trust, mise en place d'un SOC miniature, etc.).
- **Active Directory lab** : domaine Windows déployé sur Proxmox pour pratiquer les attaques et défenses (Kerberoasting, Pass-the-Hash, BloodHound) — compétences très recherchées en entreprise et en Cyber.
- **SIEM maison** : stack Wazuh ou ELK pour ingérer des logs du lab, créer des règles de détection et s'initier à la supervision sécurité.
- **Honeypot** : déploiement d'un Cowrie ou T-Pot exposé pour observer de vraies tentatives d'attaque et analyser les comportements malveillants dans un cadre contrôlé.
- **Pipeline CI/CD complet** : Gitea (self-hosted) + Woodpecker CI + Harbor + ArgoCD — les étudiants disposent d'un workflow GitOps de bout en bout, de la PR au déploiement en production.
- **Templates de VMs préconfigurées par cours** : chaque module dispose d'une image Proxmox prête à cloner. Les étudiants démarrent directement sans setup, les professeurs gagnent du temps en cours.
- **Capture et analyse de trafic réseau** : port SPAN sur le switch pour faire du Wireshark sur du trafic réel dans un environnement maîtrisé — idéal pour les cours réseau et sécurité.
- **BGP et routage avancé** : simulation d'AS (systèmes autonomes) avec des VMs pour les cours réseau de 4e/5e année.
- **Entraînement aux certifications** : environnement dédié pour préparer les certifications CKA (Kubernetes), LPIC (Linux) ou CompTIA Security+.
- **Documentation centralisée (BookStack)** : wiki interne self-hosted pour documenter l'ensemble du lab, liée à Gitea.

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

Le projet repose intégralement sur des technologies open source, gratuites et largement utilisées en entreprise :

- **Proxmox** — hyperviseur pour la virtualisation
- **K3s** — distribution Kubernetes légère
- **Terraform** — Infrastructure as Code
- **Ansible** — automatisation de configuration
- **Harbor** — registry de conteneurs
- **OPNsense** — pare-feu/routeur avec gestion des VLANs, DNS, règles de filtrage
- **Tailscale** — VPN mesh pour la communication interne entre les nœuds du lab
- **Packer** — création d'images de machines
- **ArgoCD** — déploiement GitOps
- **Cosign / Kyverno** — sécurité et politiques d'admission dans Kubernetes
- **Ludus** — orchestration de labs cyber éphémères sur Proxmox (environnements AD, pentests, CTF)
- **Lynis / OpenSCAP** — audit et durcissement de systèmes Linux
- **Wazuh / ELK** — SIEM pour la détection d'intrusion et la supervision sécurité
- **Cowrie / T-Pot** — honeypots pour l'observation d'attaques réelles
- **Gitea + Woodpecker CI** — forge Git et CI/CD self-hosted
- **Forgejo** — Forge git + CI/CD self-host, fork de Gitea, alternative proposé à Gitea + Woodpecker
- **BloodHound** — cartographie et analyse des chemins d'attaque Active Directory
- **Authentik** — self-hosted, open source IdP, SSO central pour tous les services du lab
- **BookStack** — wiki interne self-hosted pour la documentation du lab (runbooks, guides par module, procédures d'administration)
- **Falco** — runtime security across hosts, containers, Kubernetes. Can be integrated with Wazuh

---

## Modèle communautaire et gouvernance

Le lab fonctionne sur un modèle **communautaire et bénévole** :

- **Administrateur principal (5e année)** : responsable de l'architecture, de la mise en place initiale et de la montée en compétence des nouveaux membres. Assure la continuité du projet avant son départ.
- **Administrateur junior (4e année)** : accompagne le 5e année, monte en compétences tout au long de l'année, et prend le relais l'année suivante pour assurer la pérennité du lab.
- **Contributeurs volontaires** : tout étudiant peut contribuer, proposer de nouveaux cas d'usage, documenter, ou aider à la maintenance.

Ce modèle garantit une **transmission des connaissances d'une promotion à l'autre**, sans dépendance à une personne unique.

### Règles d'usage et bon sens

Le lab est une ressource partagée et de confiance. Son bon fonctionnement repose sur le respect de quelques règles fondamentales :

- L'accès au lab est **réservé à l'infrastructure de l'école** — aucun accès externe n'est prévu. Le lab n'est utilisable que depuis le réseau du campus, ce qui garantit un cadre maîtrisé et évite tout mésusage depuis l'extérieur.
- Les utilisateurs s'engagent à **ne pas perturber les environnements des autres**, à ne pas consommer abusivement les ressources, et à signaler tout incident.
- **Les administrateurs sont libres de révoquer l'accès** de tout utilisateur en cas de comportement inapproprié, d'abus ou de non-respect des règles — sans justification obligatoire. Le lab étant communautaire et bénévole, le maintien d'un environnement sain prime sur tout.

---

## Matériel

### Serveur de virtualisation

- **Serveur d'occasion** (ex. Dell PowerEdge ou équivalent) — ~1 600 €
- 256 Go de RAM
- Permet de provisionner des machines virtuelles à la volée, segmenter les environnements par étudiant ou par cours

### Stockage

- **NAS 4 baies** — ~500 €
- Stockage centralisé pour les images, sauvegardes et snapshots

### Réseau et infrastructure physique

L'infrastructure réseau est un composant central du lab. Elle repose sur des solutions open source professionnelles :

- **OPNsense** (pare-feu / routeur) — installé sur un mini-PC dédié (ex. Topton N150 ou appliance Protectli). Gère le filtrage, le NAT, les règles inter-VLAN et la sécurité périmétrique.
- **VLANs** — segmentation du réseau par usage : VLAN étudiant, VLAN administration, VLAN lab cyber isolé, VLAN professseur. Chaque environnement est cloisonné pour éviter les interférences et reproduire une architecture d'entreprise réelle.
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

> Le matériel d'occasion est privilégié pour réduire les coûts tout en maintenant des performances suffisantes pour les usages visés.

### Budget Annuel

| Élément                                  | Coût estimé                                    |
| ---------------------------------------- | ---------------------------------------------- |
| Maintance (Disque Cassé, câbles, etc...) | ~ (Peut-être mettre un budget fix par an ? ) € |
| Électricité                              | ~ ??? €                                        |
| **Total estimé**                         | **~??? €**                                     |

---

## Annexe — Documentation officielle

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
| BookStack | <https://www.bookstackapp.com/docs> |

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

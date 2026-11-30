# SOC Home Lab — m21.lab

Lab de sécurité personnel pour la mise en pratique d'architectures SOC : Active Directory, SIEM, firewall nouvelle génération, gestion des incidents, gestion de parc, et scénarios d'attaque/défense.

## 🎯 Objectifs

- Reproduire une infrastructure d'entreprise réaliste pour l'entraînement en détection et réponse à incident
- Pratiquer des scénarios d'attaque offensifs (red team) et leur détection côté défense (blue team)
- Monter en compétences sur des outils SOC réels : SIEM, gestion des incidents, gestion de parc, firewall

## 🏗️ Architecture

Réseau LAN dédié (`192.168.50.0/24`) derrière un firewall OPNsense faisant office de passerelle vers Internet (NAT).

| Composant | Rôle | IP |
|---|---|---|
| OPNsense | Firewall / IPS (Suricata) | Gateway |
| SRV-AD1 | Contrôleur de domaine (`m21.lab`) | 192.168.50.10 |
| WIN11 | Poste client Windows | 192.168.50.30 |
| Wazuh | SIEM (v4.14.4-1) | 192.168.50.40 |
| TheHive | Gestion d'incidents | 192.168.50.60 |
| Kali Linux | Poste attaquant | 192.168.50.129 |
| GLPI | Gestion de parc (Docker) | Port 8080 |

![Architecture du SOC](screenshots/architecture-soc.png)

> Schéma détaillé et choix réseau dans [`docs/architecture.md`](docs/architecture.md)

## 🧰 Stack technique

- **Virtualisation** : Proxmox VE sur serveur physique (Dell PowerEdge R430, RAID5) — migré depuis VMware Workstation
- **Annuaire** : Active Directory (Windows Server 2025), domaine `m21.lab`, 17 OU, 38 utilisateurs
- **SIEM** : Wazuh + tableaux de bord SOC personnalisés (OpenSearch Dashboards), déploiement des agents automatisé avec Ansible
- **Gestion des incidents** : TheHive, alimenté automatiquement par Wazuh
- **Firewall/IPS** : OPNsense + Suricata (migration depuis pfSense, abandonné pour cause de mises à jour payantes)
- **ITSM** : GLPI 11 avec intégration AD complète + chatbot helpdesk custom (HTML/JS, API REST GLPI)
- **Attaque** : Kali Linux, Nmap, NetExec, BloodHound CE, Impacket, GoPhish

## ✅ État d'avancement

- [x] Déploiement AD (domaine, OU, utilisateurs)
- [x] Intégration GLPI ↔ AD
- [x] Chatbot helpdesk GLPI (9 étapes, API REST)
- [x] Migration pfSense → OPNsense
- [x] Suricata en mode IPS + remontée des logs OPNsense vers Wazuh (syslog)
- [x] Déploiement de TheHive et intégration Wazuh → TheHive
- [x] Campagne de phishing complète (GoPhish + Postfix/Dovecot) : envoi, ouverture, clic, capture de credentials — 50 % de compromission sur le périmètre testé
- [x] Scénarios d'attaque : reconnaissance, brute-force SMB, BloodHound, DCSync, Pass-the-Hash
- [x] Simulations inspirées de groupes réels : LockBit (mouvement latéral, suppression des sauvegardes locales), APT28 (DCSync), NoName057(16) (déni de service réseau)
- [x] Tableaux de bord SOC personnalisés
- [x] Automatisation du déploiement des agents Wazuh avec Ansible
- [x] Résolution du routing LAN → Internet via OPNsense
- [x] Migration vers serveur physique (Dell PowerEdge R430, Proxmox)
- [x] Supervision du [lab Zero Trust](https://github.com/didilor/zero-trust-lab) par Wazuh (interconnexion via OPNsense)
- [x] Exercice PRA/PCA : panne simulée du contrôleur de domaine, reprise en ~23 minutes

## 📸 Captures

**Agents Wazuh connectés (lab SOC et lab Zero Trust)**

![Agents Wazuh](screenshots/wazuh-agents.png)

**Flux automatisé Wazuh → TheHive**

![Flux Wazuh vers TheHive](screenshots/flux-wazuh-thehive.png)

**Alertes Wazuh reçues automatiquement dans TheHive**

![Alertes dans TheHive](screenshots/thehive-alertes.png)

**Résultats de la campagne de phishing GoPhish**

![Résultats GoPhish](screenshots/gophish-resultats.png)

## 🐛 Problèmes rencontrés et résolus

Voir [`docs/troubleshooting.md`](docs/troubleshooting.md) — notamment les conflits de heap JVM sur l'indexeur Wazuh et les permissions sur les sauvegardes.

## ⚔️ Scénarios d'attaque/défense

Voir le dossier [`attack-scenarios/`](attack-scenarios/) pour le détail des simulations menées (BloodHound/DCSync, Pass-the-Hash, campagne GoPhish) et leur détection côté Wazuh.

## 🚀 Roadmap

- [ ] Second contrôleur de domaine (point de défaillance unique identifié lors de l'exercice PRA/PCA)
- [ ] Extension de la supervision aux équipements réseau et applications métiers
- [ ] Automatisation de la réponse aux incidents (SOAR)

## ⚠️ Note

Ce lab est un environnement **isolé à usage pédagogique**. Les configurations partagées ici sont nettoyées de tout secret ou mot de passe réel — voir `.gitignore` et les placeholders utilisés dans la documentation.

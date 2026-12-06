# Infrastructure réseau multi-zones sécurisée

Conception, sécurisation et supervision d'une infrastructure d'entreprise en environnement virtualisé : réseau segmenté (DMZ, VLANs, OSPF, HSRP), Active Directory et GPO, serveur web IIS, pare-feu Linux, détection d'intrusion Suricata, SIEM Wazuh et bastion d'administration Apache Guacamole.

**Auteur :** KANDZA Vann Kevine René, Licence 3 Réseaux, Télécommunications & Cybersécurité (LRT3 CS)
**Date :** novembre 2026

## Dossier technique

Le dossier complet, avec les schémas, la configuration et les preuves de fonctionnement (captures), est disponible ici :

**[Dossier_Technique_Infrastructure_Reseau_Securite.pdf](Dossier_Technique_Infrastructure_Reseau_Securite.pdf)** (18 pages)

## Architecture en bref

L'infrastructure sépare les flux selon leur niveau de sensibilité :

| Zone | Réseau | Rôle |
|---|---|---|
| Périmètre | `192.168.100.0/24` | pfSense (NAT, filtrage), sonde Suricata |
| DMZ | `172.16.0.0/16` | Serveur web IIS, DNS, pare-feu Linux |
| Dorsale OSPF | `10.0.1.0/30`, `10.0.2.0/30`, `10.0.3.0/30` | Routeurs R1, R2, R3 (Cisco IOS) |
| Serveurs | `192.168.1.0/24` | Active Directory, DHCP/DNS, Wazuh, Guacamole |
| LAN utilisateurs | `192.168.10.0/24`, `.20.0/24`, `.30.0/24` | VLAN 10 USERS, VLAN 20 IT, VLAN 30 RH |

## Ce que le projet démontre

**Réseau**
- Routage dynamique OSPF multi-aires, avec voisinages vérifiés (`show ip ospf neighbor`)
- Routage inter-VLAN 802.1Q, relais DHCP centralisé (`ip helper-address`)
- Spanning Tree avec placement de la racine par VLAN, redondance de passerelle HSRP

**Systèmes et annuaire**
- Windows Server 2022 : AD DS, DNS, DHCP, services de certificats (AD CS), GPO
- Domaine `entreprise.fr` étendu aux postes du LAN
- Site web hébergé sous IIS en DMZ

**Sécurité**
- Pare-feu Linux à états (`iptables`, politique Default Deny, journalisation, limitation ICMP)
- Détection d'intrusion Suricata 8.0.3 avec consultation des alertes dans EveBox
- Durcissement des hôtes Linux de la DMZ avec Fail2Ban
- SIEM Wazuh : agent sur le contrôleur de domaine, serveur critique supervisé en priorité

**Administration**
- Bastion web Apache Guacamole déployé avec Docker : sessions SSH et RDP depuis le navigateur

## Technologies

Cisco IOS · pfSense · Ubuntu Server 26.04 LTS · Windows Server 2022 · Windows 11 · iptables · Fail2Ban · Suricata · EveBox · Wazuh · Docker · Apache Guacamole · VirtualBox · VMware

## Limites identifiées et pistes d'amélioration

Le dossier détaille aussi les axes de durcissement prévus :
- Routeur de secours HSRP (R3 est actif, le standby reste à configurer)
- HTTPS et authentification multifacteur sur Guacamole, certificats de confiance pour Wazuh
- Filtrage du trafic LAN vers DMZ limité aux ports nécessaires
- Passage de Suricata en mode IPS et extension de Wazuh aux autres machines

## Remarque

Il s'agit d'un laboratoire pédagogique virtualisé. Les adresses IP sont privées et aucune donnée réelle n'y figure.

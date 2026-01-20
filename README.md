# 📊 Infrastructure Cloud de Supervision Centralisée sous AWS

**Auteur :** Yazid  
**Encadrant :** Prof. Azeddine KHIAT  
**Année universitaire :** 2025/2026

## 🎯 Objectif
Déployer une infrastructure de monitoring centralisée sur AWS avec Zabbix (Docker) pour surveiller un parc hybride (Linux & Windows).

## 📁 Structure du dépôt
- `config/` : Fichiers de configuration (docker-compose, agents Zabbix)
- **Rapport complet & captures d'écran** : Disponible dans [le Google Docs du projet](https://docs.google.com/document/d/1yz7fsobY5H9o6ngg-gS3zgv1hiK9ek9HcJjJQxn6v4c/edit?tab=t.0)

## 🔧 Architecture déployée
- **Réseau** : 1 VPC avec sous-réseau public (Yazid-VPC)
- **Sécurité** : Security Group (Yazid-SG) avec ports 80,443,10050,10051,22,3389
- **Instances EC2** :
  - Serveur Zabbix : t3.large Ubuntu + Docker
  - Client Linux : t3.medium Ubuntu
  - Client Windows : t3.large Windows Server

## 🚀 Installation rapide
1. Cloner le dépôt
2. Déployer l'infrastructure AWS (VPC, SG, instances)
3. Sur le serveur Zabbix : `docker-compose -f config/docker-compose.yml up -d`
4. Accéder à l'interface : `http://98.86.162.189`

## 📄 Documentation complète
Toutes les étapes détaillées, captures d'écran et procédures sont documentées dans le rapport Google Docs.

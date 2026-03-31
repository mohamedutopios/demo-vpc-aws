# Déploiement AWS Console — Architecture 3-Tiers Sécurisée
## AppCloud : Python Flask + PostgreSQL sur EC2 Docker

> **Public cible** : Formateurs / étudiants en Cloud/DevOps/Cyber
> **Durée estimée** : 2h30 à 3h
> **Région recommandée** : `eu-west-3` (Paris)

---

## Table des matières

1. [Prérequis](#1-prérequis)
2. [Création du VPC](#2-création-du-vpc)
3. [Création des sous-réseaux](#3-création-des-sous-réseaux)
4. [Internet Gateway et Table de routage](#4-internet-gateway-et-table-de-routage)
5. [Network ACL (NACL)](#5-network-acl-nacl)
6. [Security Groups](#6-security-groups)
7. [Key Pair SSH](#7-key-pair-ssh)
8. [Lancement des EC2](#8-lancement-des-ec2)
9. [Installation Docker sur les EC2](#9-installation-docker-sur-les-ec2)
10. [Déploiement des conteneurs](#10-déploiement-des-conteneurs)
11. [Vérifications et tests](#11-vérifications-et-tests)
12. [Éléments de sécurité complémentaires](#12-éléments-de-sécurité-complémentaires)
13. [Architecture finale récapitulative](#13-architecture-finale-récapitulative)

---

## 1. Prérequis

### 1.1 Compte AWS

- Compte AWS actif avec droits **AdministratorAccess** (ou politique custom EC2/VPC/IAM)
- MFA activé sur le compte root (bonne pratique de sécurité)
- Budget alert configuré pour éviter les surprises de facturation

### 1.2 Poste de travail

- Terminal SSH (Linux/macOS natif, Windows → Git Bash ou WSL)
- Docker Desktop installé (pour tests en local avant déploiement)
- AWS CLI installé et configuré (optionnel mais recommandé)

### 1.3 Plan d'adressage réseau

| Composant | CIDR / Valeur |
|---|---|
| VPC | `10.0.0.0/16` |
| Sous-réseau Public (Web) | `10.0.1.0/24` |
| Sous-réseau Privé App (Backend) | `10.0.2.0/24` |
| Sous-réseau Privé DB (PostgreSQL) | `10.0.3.0/24` |
| Zone de disponibilité | `eu-west-3a` |

### 1.4 Flux réseau autorisés

```
Internet
    │  80/443 (TCP)
    ▼
[EC2-WEB — SG-WEB]  ──── 5000 (TCP) ────▶  [EC2-BACKEND — SG-BACKEND]
                                                      │
                                               5432 (TCP)
                                                      ▼
                                          [EC2-POSTGRES — SG-POSTGRES]
```

> **Règle absolue** : Seul le sous-réseau public peut initier des connexions vers Internet. Les sous-réseaux privés n'ont **aucune** route Internet.

### 1.5 Récupérer son IP publique (pour les règles SSH)

Avant de commencer, noter son IP publique personnelle (celle de sa box/routeur) :

```bash
curl https://ifconfig.me
# Exemple : 90.x.x.x
```

Elle sera notée `VOTRE_IP/32` dans tout le guide et s'utilise **uniquement sur le sous-réseau public** (EC2-WEB).

---

## 2. Création du VPC

```
Console AWS → VPC → Vos VPC → Créer un VPC
```

1. Sélectionner la région **Europe (Paris) eu-west-3** en haut à droite
2. VPC → **Vos VPC** → **Créer un VPC**

| Champ | Valeur |
|---|---|
| **Option** | VPC uniquement |
| **Balise Nom** | `AppCloud-VPC` |
| **Bloc CIDR IPv4** | `10.0.0.0/16` |
| **Bloc CIDR IPv6** | Aucun |

3. **Créer un VPC** → noter l'**ID du VPC**

### Activer la résolution DNS

4. Sélectionner `AppCloud-VPC` → **Actions** → **Modifier les paramètres du VPC**
5. Cocher ✅ **Activer les noms d'hôte DNS** et ✅ **Activer la résolution DNS**
6. **Enregistrer**

---

## 3. Création des sous-réseaux

```
VPC → Sous-réseaux → Créer un sous-réseau → sélectionner AppCloud-VPC
```

Créer les 3 sous-réseaux en une seule fois avec **Ajouter un nouveau sous-réseau** :

| Nom | Zone | CIDR |
|---|---|---|
| `AppCloud-Subnet-Public` | `eu-west-3a` | `10.0.1.0/24` |
| `AppCloud-Subnet-Private-App` | `eu-west-3a` | `10.0.2.0/24` |
| `AppCloud-Subnet-Private-DB` | `eu-west-3a` | `10.0.3.0/24` |

**Activer l'IP publique automatique sur le sous-réseau public uniquement** :

- Sélectionner `AppCloud-Subnet-Public` → **Actions** → **Modifier les paramètres d'attribution IP automatique**
- Cocher ✅ **Activer l'attribution automatique d'adresses IPv4 publiques** → **Enregistrer**

> Ne **pas** activer cette option sur les sous-réseaux privés.

---

## 4. Internet Gateway et Table de routage

### Internet Gateway

```
VPC → Passerelles Internet → Créer une passerelle Internet
```

| Champ | Valeur |
|---|---|
| **Balise Nom** | `AppCloud-IGW` |

Après création → **Attacher au VPC** → `AppCloud-VPC`.

### Table de routage publique

```
VPC → Tables de routage → Créer une table de routage
```

| Champ | Valeur |
|---|---|
| **Nom** | `AppCloud-RT-Public` |
| **VPC** | `AppCloud-VPC` |

- Onglet **Routes** → **Modifier les routes** → **Ajouter une route** :

| Destination | Cible |
|---|---|
| `0.0.0.0/0` | `AppCloud-IGW` |

- Onglet **Associations de sous-réseaux** → **Modifier** → cocher ✅ `AppCloud-Subnet-Public`

### Tables de routage privées

Les sous-réseaux privés utilisent la table principale du VPC (route locale uniquement `10.0.0.0/16 → local`). **Ne pas** ajouter de route vers l'IGW.

---

## 5. Network ACL (NACL)

> ⚠️ **Rappel fondamental** : Les NACL sont **sans état**. Pour chaque connexion TCP initiée par l'EC2 (ex: `dnf install`, `docker pull`), il faut autoriser **explicitement** le port de destination en sortie ET les ports éphémères (1024-65535) en entrée pour les réponses. Oublier une règle bloque silencieusement le trafic.

```
VPC → ACL réseau → Créer une ACL réseau
```

---

### 5.1 NACL pour le sous-réseau Public

**Créer** `AppCloud-NACL-Public` dans `AppCloud-VPC`.

#### Règles entrantes (Inbound)

| N° | Type | Port | Source | Action |
|---|---|---|---|---|
| 100 | HTTP (80) | 80 | `0.0.0.0/0` | ✅ Autoriser |
| 110 | HTTPS (443) | 443 | `0.0.0.0/0` | ✅ Autoriser |
| 120 | SSH (22) | 22 | `VOTRE_IP/32` | ✅ Autoriser |
| 130 | TCP personnalisé | 1024-65535 | `0.0.0.0/0` | ✅ Autoriser |
| 32767 | Tout | Tout | `0.0.0.0/0` | 🚫 Refuser |

> La règle 130 autorise les **ports éphémères** : réponses HTTP/HTTPS vers les navigateurs des utilisateurs, et retours des connexions sortantes de l'EC2 (dnf, docker pull).

#### Règles sortantes (Outbound)

| N° | Type | Port | Destination | Action |
|---|---|---|---|---|
| 100 | HTTPS (443) | 443 | `0.0.0.0/0` | ✅ Autoriser |
| 110 | HTTP (80) | 80 | `0.0.0.0/0` | ✅ Autoriser |
| 120 | TCP personnalisé | 5000 | `10.0.2.0/24` | ✅ Autoriser |
| 130 | TCP personnalisé | 1024-65535 | `0.0.0.0/0` | ✅ Autoriser |
| 32767 | Tout | Tout | `0.0.0.0/0` | 🚫 Refuser |

> ⚠️ **Correction vs version initiale** : Les règles 100 et 110 (443 et 80 sortants) sont **indispensables**. Sans elles, l'EC2-WEB ne peut pas télécharger Docker (`dnf install`) ni puller des images Docker Hub — le paquet SYN est bloqué avant même de quitter la machine.

**Associer** à `AppCloud-Subnet-Public`.

---

### 5.2 NACL pour le sous-réseau Privé App

**Créer** `AppCloud-NACL-Private-App` dans `AppCloud-VPC`.

#### Règles entrantes

| N° | Type | Port | Source | Action |
|---|---|---|---|---|
| 100 | TCP personnalisé | 5000 | `10.0.1.0/24` | ✅ Autoriser |
| 110 | TCP personnalisé | 1024-65535 | `10.0.3.0/24` | ✅ Autoriser |
| 120 | SSH (22) | 22 | `10.0.1.0/24` | ✅ Autoriser |
| 32767 | Tout | Tout | `0.0.0.0/0` | 🚫 Refuser |

> ⚠️ **Correction vs version initiale** : La règle SSH (120) utilise `10.0.1.0/24` comme source, **pas votre IP publique personnelle**. Quand vous utilisez `ProxyJump` depuis votre Mac, la connexion SSH arrive dans ce sous-réseau depuis l'IP privée de EC2-WEB (`10.0.1.x`), pas depuis votre IP publique. Votre IP publique s'arrête au niveau d'EC2-WEB.

#### Règles sortantes

| N° | Type | Port | Destination | Action |
|---|---|---|---|---|
| 100 | TCP personnalisé | 5432 | `10.0.3.0/24` | ✅ Autoriser |
| 110 | TCP personnalisé | 1024-65535 | `10.0.1.0/24` | ✅ Autoriser |
| 32767 | Tout | Tout | `0.0.0.0/0` | 🚫 Refuser |

**Associer** à `AppCloud-Subnet-Private-App`.

---

### 5.3 NACL pour le sous-réseau Privé DB

**Créer** `AppCloud-NACL-Private-DB` dans `AppCloud-VPC`.

#### Règles entrantes

| N° | Type | Port | Source | Action |
|---|---|---|---|---|
| 100 | TCP personnalisé | 5432 | `10.0.2.0/24` | ✅ Autoriser |
| 32767 | Tout | Tout | `0.0.0.0/0` | 🚫 Refuser |

#### Règles sortantes

| N° | Type | Port | Destination | Action |
|---|---|---|---|---|
| 100 | TCP personnalisé | 1024-65535 | `10.0.2.0/24` | ✅ Autoriser |
| 32767 | Tout | Tout | `0.0.0.0/0` | 🚫 Refuser |

**Associer** à `AppCloud-Subnet-Private-DB`.

> **Isolation totale** : Aucune règle vers Internet. La base de données est complètement coupée du monde extérieur.

---

## 6. Security Groups

> ⚠️ **Ordre de création obligatoire** : Créer SG-WEB **en premier**, car SG-BACKEND le référence comme source. Si SG-WEB n'existe pas encore, il n'apparaîtra pas dans la liste lors de la création de SG-BACKEND.

```
EC2 → Sécurité → Groupes de sécurité → Créer un groupe de sécurité
```

---

### 6.1 SG-WEB — Créer EN PREMIER

| Champ | Valeur |
|---|---|
| **Nom** | `SG-WEB` |
| **Description** | `Security Group EC2 Web - Nginx Reverse Proxy` |
| **VPC** | `AppCloud-VPC` |

#### Règles entrantes

| Type | Port | Source | Description |
|---|---|---|---|
| HTTP | 80 | `0.0.0.0/0` | Accès HTTP public |
| HTTPS | 443 | `0.0.0.0/0` | Accès HTTPS public |
| SSH | 22 | `VOTRE_IP/32` | Admin SSH restreint |

#### Règles sortantes

Supprimer la règle "Tout le trafic" et ajouter :

| Type | Port | Destination | Description |
|---|---|---|---|
| HTTPS | 443 | `0.0.0.0/0` | dnf install, docker pull, AWS APIs |
| HTTP | 80 | `0.0.0.0/0` | Dépôts HTTP (mirrors yum) |
| TCP personnalisé | 5000 | `10.0.2.0/24` | Vers Backend Flask uniquement |

> ⚠️ **Correction vs version initiale** : Le 443 et le 80 sortants sont indispensables. Sans eux, l'instance ne peut pas installer Docker ni puller d'images — même si la NACL les autorise, le SG les bloquerait.

Après création → noter l'**ID du SG** (ex: `sg-0abc123...`).

---

### 6.2 SG-BACKEND — Créer EN SECOND

| Champ | Valeur |
|---|---|
| **Nom** | `SG-BACKEND` |
| **Description** | `Security Group EC2 Backend - Python Flask` |
| **VPC** | `AppCloud-VPC` ← vérifier que c'est le même VPC que SG-WEB |

#### Règles entrantes

| Type | Port | Source | Description |
|---|---|---|---|
| TCP personnalisé | 5000 | `SG-WEB` (référence SG) | Flask depuis Web uniquement |
| SSH | 22 | `10.0.1.0/24` | SSH via bastion EC2-WEB |

> **Comment référencer SG-WEB** : dans le champ Source, choisir le type **Groupe de sécurité** puis taper `SG-W` ou coller directement l'ID `sg-0abc123...`. Si SG-WEB n'apparaît pas → vérifier que SG-BACKEND est créé dans le même VPC `AppCloud-VPC`.

#### Règles sortantes

Supprimer "Tout le trafic" et ajouter :

| Type | Port | Destination | Description |
|---|---|---|---|
| TCP personnalisé | 5432 | `10.0.3.0/24` | Vers PostgreSQL uniquement |

---

### 6.3 SG-POSTGRES — Créer EN DERNIER

| Champ | Valeur |
|---|---|
| **Nom** | `SG-POSTGRES` |
| **Description** | `Security Group EC2 PostgreSQL - Base de données` |
| **VPC** | `AppCloud-VPC` |

#### Règles entrantes

| Type | Port | Source | Description |
|---|---|---|---|
| TCP personnalisé | 5432 | `SG-BACKEND` (référence SG) | PostgreSQL depuis Backend uniquement |

#### Règles sortantes

**Supprimer toutes les règles sortantes.** Le SG étant avec état, les réponses TCP aux requêtes entrantes sont automatiquement autorisées.

---

## 7. Key Pair SSH

```
EC2 → Réseau & Sécurité → Paires de clés → Créer une paire de clés
```

| Champ | Valeur |
|---|---|
| **Nom** | `appcloud-keypair` |
| **Type** | RSA |
| **Format** | `.pem` (Linux/macOS) |

Après téléchargement automatique du `.pem` :

```bash
mv ~/Downloads/appcloud-keypair.pem ~/.ssh/
chmod 400 ~/.ssh/appcloud-keypair.pem
```

> **Critique** : Sans `chmod 400`, SSH refusera la clé avec l'erreur "UNPROTECTED PRIVATE KEY FILE". Ce fichier ne peut pas être re-téléchargé depuis AWS.

---

## 8. Lancement des EC2

```
EC2 → Instances → Lancer des instances
```

### User Data Docker (commun à EC2-WEB)

À coller dans **Détails avancés → Données utilisateur** lors du lancement :

```bash
#!/bin/bash
set -e
exec > /var/log/user-data.log 2>&1

echo "[$(date)] Début installation Docker..."

dnf update -y
dnf install -y docker

systemctl start docker
systemctl enable docker
usermod -aG docker ec2-user

curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

echo "[$(date)] Docker  : $(docker --version)"
echo "[$(date)] Compose : $(docker-compose --version)"
echo "[$(date)] Terminé ✓"
```

> **Différences avec un script manuel** : pas de `sudo` (s'exécute en root), pas de `exit` à la fin (stopperait le boot), log disponible dans `/var/log/user-data.log`.

> ✅ **Ce User Data est utilisé sur les 3 instances** (EC2-WEB, EC2-BACKEND, EC2-POSTGRES). Au moment du lancement, les Security Groups et NACL sont temporairement ouverts (tout trafic autorisé) pour que le boot puisse télécharger Docker. Une fois tout installé et déployé, on applique les règles de sécurité finales (section 10).

---

> 🔓 **Stratégie de déploiement** : Au lancement des 3 instances, les Security Groups utilisent des règles **temporairement ouvertes** (tout trafic autorisé en sortie) pour permettre au User Data de télécharger Docker. Les règles de sécurité finales seront appliquées en section 10, une fois tout installé et déployé.

### 8.1 EC2-WEB (Sous-réseau Public)

| Paramètre | Valeur |
|---|---|
| **Nom** | `AppCloud-EC2-WEB` |
| **AMI** | Amazon Linux 2023 |
| **Type** | `t2.micro` |
| **Paire de clés** | `appcloud-keypair` |
| **VPC** | `AppCloud-VPC` |
| **Sous-réseau** | `AppCloud-Subnet-Public` |
| **IP publique auto** | **Activer** |
| **SG** | `SG-WEB-TEMP` (voir ci-dessous) |
| **Stockage** | 20 Go gp3 |
| **User Data** | Script Docker ci-dessus |

Tags : `Name=AppCloud-EC2-WEB`, `Role=web`, `Project=AppCloud`

✅ Après lancement → noter **IP publique** (ex: `15.x.x.x`) et **IP privée** (`10.0.1.x`)

---

### 8.2 EC2-BACKEND (Sous-réseau Privé App)

| Paramètre | Valeur |
|---|---|
| **Nom** | `AppCloud-EC2-BACKEND` |
| **AMI** | Amazon Linux 2023 |
| **Type** | `t2.micro` |
| **Paire de clés** | `appcloud-keypair` |
| **VPC** | `AppCloud-VPC` |
| **Sous-réseau** | `AppCloud-Subnet-Private-App` |
| **IP publique auto** | **Désactiver** |
| **SG** | `SG-BACKEND-TEMP` (voir ci-dessous) |
| **Stockage** | 20 Go gp3 |
| **User Data** | Script Docker ci-dessus |

✅ Après lancement → noter **IP privée** (`10.0.2.x`)

---

### 8.3 EC2-POSTGRES (Sous-réseau Privé DB)

| Paramètre | Valeur |
|---|---|
| **Nom** | `AppCloud-EC2-POSTGRES` |
| **AMI** | Amazon Linux 2023 |
| **Type** | `t2.micro` |
| **Paire de clés** | `appcloud-keypair` |
| **VPC** | `AppCloud-VPC` |
| **Sous-réseau** | `AppCloud-Subnet-Private-DB` |
| **IP publique auto** | **Désactiver** |
| **SG** | `SG-POSTGRES-TEMP` (voir ci-dessous) |
| **Stockage** | 30 Go gp3 |
| **User Data** | Script Docker ci-dessus |

✅ Après lancement → noter **IP privée** (`10.0.3.x`)

---

### 8.4 Security Groups temporaires pour le boot

Avant de lancer les EC2, créer 3 Security Groups temporaires avec des règles ouvertes. Ils seront **remplacés par les SG définitifs en section 10** après déploiement.

```
EC2 → Groupes de sécurité → Créer un groupe de sécurité
```

**SG-WEB-TEMP**

| Champ | Valeur |
|---|---|
| **Nom** | `SG-WEB-TEMP` |
| **VPC** | `AppCloud-VPC` |

Règles entrantes : SSH 22 depuis `VOTRE_IP/32`
Règles sortantes : Tout le trafic vers `0.0.0.0/0` ← laisser la règle par défaut

---

**SG-BACKEND-TEMP**

| Champ | Valeur |
|---|---|
| **Nom** | `SG-BACKEND-TEMP` |
| **VPC** | `AppCloud-VPC` |

Règles entrantes : SSH 22 depuis `10.0.1.0/24`
Règles sortantes : Tout le trafic vers `0.0.0.0/0` ← laisser la règle par défaut

---

**SG-POSTGRES-TEMP**

| Champ | Valeur |
|---|---|
| **Nom** | `SG-POSTGRES-TEMP` |
| **VPC** | `AppCloud-VPC` |

Règles entrantes : SSH 22 depuis `10.0.1.0/24`
Règles sortantes : Tout le trafic vers `0.0.0.0/0` ← laisser la règle par défaut

---

### 8.5 NACL temporaires pour le boot

De même, modifier temporairement les NACL pour autoriser tout le trafic sortant :

**NACL-Private-App** — sortantes : remplacer les règles par :

| N° | Type | Port | Destination | Action |
|---|---|---|---|---|
| 100 | Tout le trafic | Tout | `0.0.0.0/0` | ✅ Autoriser |

**NACL-Private-DB** — sortantes : même chose :

| N° | Type | Port | Destination | Action |
|---|---|---|---|---|
| 100 | Tout le trafic | Tout | `0.0.0.0/0` | ✅ Autoriser |

Et ajouter en entrée sur les deux NACL privées :

| N° | Type | Port | Source | Action |
|---|---|---|---|---|
| 95 | TCP personnalisé | 1024-65535 | `0.0.0.0/0` | ✅ Autoriser |

Et ajouter la route Internet sur la table principale :

```
VPC → Tables de routage → table principale → Routes → Modifier
Ajouter : 0.0.0.0/0 → AppCloud-IGW
```

---

**Tableau récapitulatif des IPs** :

| Instance | IP publique | IP privée |
|---|---|---|
| EC2-WEB | `15.x.x.x` | `10.0.1.x` |
| EC2-BACKEND | — | `10.0.2.x` |
| EC2-POSTGRES | — | `10.0.3.x` |

---

## 9. Vérification de l'installation Docker

Le User Data s'est exécuté automatiquement au boot sur les 3 instances. Vérifier que tout s'est bien passé avant de déployer les conteneurs.

### 9.1 Vérifier sur EC2-WEB

```bash
ssh -i ~/.ssh/appcloud-keypair.pem ec2-user@15.x.x.x

cat /var/log/user-data.log
# Doit se terminer par : Installation terminée ✓

exit  # reconnecter pour activer le groupe docker
ssh -i ~/.ssh/appcloud-keypair.pem ec2-user@15.x.x.x
docker ps            # doit fonctionner sans sudo
docker-compose --version
```

### 9.2 Connexion aux instances privées via bastion

```bash
# Vers EC2-BACKEND
ssh -i ~/.ssh/appcloud-keypair.pem -J ec2-user@15.x.x.x ec2-user@10.0.2.x

# Vers EC2-POSTGRES
ssh -i ~/.ssh/appcloud-keypair.pem -J ec2-user@15.x.x.x ec2-user@10.0.3.x
```

> La connexion SSH arrive dans les sous-réseaux privés depuis l'IP privée d'EC2-WEB (`10.0.1.x`).

### 9.3 Vérifier sur EC2-BACKEND et EC2-POSTGRES

Même vérification sur chaque instance privée :

```bash
cat /var/log/user-data.log
# Doit se terminer par : Installation terminée ✓

exit  # reconnecter pour activer le groupe docker
# Se reconnecter via bastion puis :
docker ps
docker-compose --version
```

### 9.4 Si le User Data a échoué

```bash
# Vérifier la cause dans le log
cat /var/log/user-data.log
# Souvent : timeout réseau → les règles temporaires n'étaient pas en place au boot

# Relancer manuellement
sudo dnf install -y docker && \
sudo systemctl start docker && \
sudo systemctl enable docker && \
sudo usermod -aG docker ec2-user && \
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose && \
sudo chmod +x /usr/local/bin/docker-compose
exit  # reconnecter
```

---

> ✅ Une fois Docker vérifié sur les 3 instances → passer au déploiement des conteneurs (section 10).

---

#### PHASE 1 — Ouvrir temporairement l'accès Internet (5 modifications)

**1. Table de routage principale** — ajouter une route Internet

```
VPC → Tables de routage → table principale (AppCloud-VPC) → Routes → Modifier les routes
```

| Destination | Cible |
|---|---|
| `0.0.0.0/0` | `AppCloud-IGW` |

---

**2. NACL-Private-App** — règles sortantes → Modifier

```
VPC → ACL réseau → AppCloud-NACL-Private-App → Règles sortantes → Modifier
```

Ajouter :

| N° | Type | Port | Destination | Action |
|---|---|---|---|---|
| 90 | HTTPS (443) | 443 | `0.0.0.0/0` | ✅ Autoriser |
| 91 | HTTP (80) | 80 | `0.0.0.0/0` | ✅ Autoriser |

**NACL-Private-App** — règles entrantes → Modifier

Ajouter :

| N° | Type | Port | Source | Action |
|---|---|---|---|---|
| 95 | TCP personnalisé | 1024-65535 | `0.0.0.0/0` | ✅ Autoriser |

---

**3. NACL-Private-DB** — règles sortantes → Modifier

```
VPC → ACL réseau → AppCloud-NACL-Private-DB → Règles sortantes → Modifier
```

Ajouter :

| N° | Type | Port | Destination | Action |
|---|---|---|---|---|
| 90 | HTTPS (443) | 443 | `0.0.0.0/0` | ✅ Autoriser |
| 91 | HTTP (80) | 80 | `0.0.0.0/0` | ✅ Autoriser |

**NACL-Private-DB** — règles entrantes → Modifier

Ajouter :

| N° | Type | Port | Source | Action |
|---|---|---|---|---|
| 95 | TCP personnalisé | 1024-65535 | `0.0.0.0/0` | ✅ Autoriser |

---

**4. SG-BACKEND** — règles sortantes → Modifier

```
EC2 → Groupes de sécurité → SG-BACKEND → Règles sortantes → Modifier
```

Ajouter :

| Type | Port | Destination |
|---|---|---|
| HTTPS | 443 | `0.0.0.0/0` |
| HTTP | 80 | `0.0.0.0/0` |

---

**5. SG-POSTGRES** — règles sortantes → Modifier

```
EC2 → Groupes de sécurité → SG-POSTGRES → Règles sortantes → Modifier
```

Ajouter :

| Type | Port | Destination |
|---|---|---|
| HTTPS | 443 | `0.0.0.0/0` |
| HTTP | 80 | `0.0.0.0/0` |

---

#### PHASE 2 — Installer Docker (sur les deux instances privées)

**Sur EC2-BACKEND :**

```bash
ssh -i ~/.ssh/appcloud-keypair.pem -J ec2-user@15.x.x.x ec2-user@10.0.2.x

sudo dnf install -y docker && \
sudo systemctl start docker && \
sudo systemctl enable docker && \
sudo usermod -aG docker ec2-user && \
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose && \
sudo chmod +x /usr/local/bin/docker-compose && \
echo "✅ $(sudo docker --version)" && \
echo "✅ $(sudo docker-compose --version)"
exit  # reconnecter pour activer le groupe docker
```

**Sur EC2-POSTGRES :**

```bash
ssh -i ~/.ssh/appcloud-keypair.pem -J ec2-user@15.x.x.x ec2-user@10.0.3.x

sudo dnf install -y docker && \
sudo systemctl start docker && \
sudo systemctl enable docker && \
sudo usermod -aG docker ec2-user && \
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose && \
sudo chmod +x /usr/local/bin/docker-compose && \
echo "✅ $(sudo docker --version)" && \
echo "✅ $(sudo docker-compose --version)"
exit  # reconnecter pour activer le groupe docker
```

---

#### PHASE 3 — Refermer exactement comme avant (5 modifications, ordre inverse)

**1. SG-POSTGRES** — règles sortantes → supprimer HTTPS (443) et HTTP (80) vers `0.0.0.0/0`

**2. SG-BACKEND** — règles sortantes → supprimer HTTPS (443) et HTTP (80) vers `0.0.0.0/0`

**3. NACL-Private-DB**
- Règles sortantes → supprimer règles **90** et **91**
- Règles entrantes → supprimer règle **95**

**4. NACL-Private-App**
- Règles sortantes → supprimer règles **90** et **91**
- Règles entrantes → supprimer règle **95**

**5. Table de routage principale** → supprimer la route `0.0.0.0/0 → AppCloud-IGW`

---

**Vérification finale — les deux instances doivent être isolées :**

```bash
# Depuis EC2-BACKEND
curl --max-time 5 https://google.com
# ❌ Attendu : Connection timed out

# Depuis EC2-POSTGRES
curl --max-time 5 https://google.com
# ❌ Attendu : Connection timed out
```

✅ Les instances privées sont à nouveau isolées d'Internet.

---

## 10. Déploiement des conteneurs

> Les règles réseau sont encore ouvertes (SG temporaires + NACL ouvertes + route IGW sur table principale). On déploie les conteneurs pendant cette fenêtre, puis on applique les règles de sécurité définitives.

---

### 10.1 Transférer le projet (depuis votre poste local)

```bash
# Vers EC2-WEB
scp -i ~/.ssh/appcloud-keypair.pem -r ./appcloud-aws/ ec2-user@15.x.x.x:~/

# Vers EC2-BACKEND (via bastion)
scp -i ~/.ssh/appcloud-keypair.pem -o "ProxyJump ec2-user@15.x.x.x" \
    -r ./appcloud-aws/ ec2-user@10.0.2.x:~/

# Vers EC2-POSTGRES (via bastion)
scp -i ~/.ssh/appcloud-keypair.pem -o "ProxyJump ec2-user@15.x.x.x" \
    -r ./appcloud-aws/ ec2-user@10.0.3.x:~/
```

---

### 10.2 EC2-POSTGRES (EN PREMIER)

```bash
ssh -i ~/.ssh/appcloud-keypair.pem -J ec2-user@15.x.x.x ec2-user@10.0.3.x

cd ~/appcloud-aws

cat > .env << 'EOF'
POSTGRES_ROOT_PASSWORD=ChangeMe_Root_2024!
DB_PASSWORD=ChangeMe_App_2024!
EOF

docker-compose -f docker-compose.postgres.yml up -d --build

# Vérifier
docker ps
docker logs appcloud-postgres
```

---

### 10.3 EC2-BACKEND (EN SECOND)

```bash
ssh -i ~/.ssh/appcloud-keypair.pem -J ec2-user@15.x.x.x ec2-user@10.0.2.x

cd ~/appcloud-aws

cat > .env << 'EOF'
DB_PRIVATE_IP=10.0.3.x
DB_PASSWORD=ChangeMe_App_2024!
SECRET_KEY=votre-cle-secrete-longue-ici
WEB_PRIVATE_IP=10.0.1.x
EOF

docker-compose -f docker-compose.backend.yml up -d --build

# Vérifier
docker ps
curl http://localhost:5000/health
```

---

### 10.4 EC2-WEB (EN DERNIER)

```bash
ssh -i ~/.ssh/appcloud-keypair.pem ec2-user@15.x.x.x

cd ~/appcloud-aws

cat > .env << 'EOF'
BACKEND_PRIVATE_IP=10.0.2.x
EOF

docker-compose -f docker-compose.web.yml up -d --build

# Vérifier
docker ps
curl http://localhost/nginx-health
curl http://localhost/health
```

---

### 10.5 Appliquer les règles de sécurité définitives

Tout est installé et déployé. On ferme maintenant les règles dans l'ordre suivant.

#### A) Remplacer les SG temporaires par les SG définitifs

Pour chaque instance EC2 :
```
EC2 → Instances → sélectionner l'instance
→ Actions → Sécurité → Modifier les groupes de sécurité
```

| Instance | Remplacer | Par |
|---|---|---|
| EC2-WEB | `SG-WEB-TEMP` | `SG-WEB` |
| EC2-BACKEND | `SG-BACKEND-TEMP` | `SG-BACKEND` |
| EC2-POSTGRES | `SG-POSTGRES-TEMP` | `SG-POSTGRES` |

> Les SG définitifs (SG-WEB, SG-BACKEND, SG-POSTGRES) ont été créés en section 6 avec les règles restrictives finales.

#### B) Remettre les NACL définitives

**NACL-Private-App** — sortantes : remettre les règles finales

| N° | Type | Port | Destination | Action |
|---|---|---|---|---|
| 100 | TCP personnalisé | 5432 | `10.0.3.0/24` | ✅ Autoriser |
| 110 | TCP personnalisé | 1024-65535 | `10.0.1.0/24` | ✅ Autoriser |
| 32767 | Tout | Tout | `0.0.0.0/0` | 🚫 Refuser |

**NACL-Private-App** — entrantes : supprimer la règle 95 si ajoutée

**NACL-Private-DB** — sortantes : remettre les règles finales

| N° | Type | Port | Destination | Action |
|---|---|---|---|---|
| 100 | TCP personnalisé | 1024-65535 | `10.0.2.0/24` | ✅ Autoriser |
| 32767 | Tout | Tout | `0.0.0.0/0` | 🚫 Refuser |

**NACL-Private-DB** — entrantes : supprimer la règle 95 si ajoutée

#### C) Supprimer la route Internet de la table principale

```
VPC → Tables de routage → table principale → Routes → Modifier
Supprimer : 0.0.0.0/0 → AppCloud-IGW
```

---

### 10.6 Vérification finale — isolation confirmée

```bash
# Depuis EC2-BACKEND — doit échouer
curl --max-time 5 https://google.com
# ❌ Connection timed out ✅

# Depuis EC2-POSTGRES — doit échouer
curl --max-time 5 https://google.com
# ❌ Connection timed out ✅

# Depuis EC2-WEB — application toujours accessible
curl http://localhost/health
# ✅ {"status": "ok", ...}
```

---

## 11. Vérifications et tests

### 11.1 Navigateur

```
http://15.x.x.x           → Page d'accueil
http://15.x.x.x/articles  → Articles
http://15.x.x.x/health    → Health check JSON
http://15.x.x.x/api/stats → Statistiques
```

### 11.2 Tests d'isolation réseau

```bash
# Depuis EC2-WEB
curl http://10.0.2.x:5000/health        # ✅ doit répondre
curl --max-time 3 http://10.0.3.x:5432  # ❌ doit timeout

# Depuis EC2-BACKEND
curl --max-time 5 https://google.com    # ❌ timeout (pas de route Internet)
```

---

## 12. Éléments de sécurité complémentaires

### 12.1 CloudTrail

```
CloudTrail → Créer un journal
```

| Paramètre | Valeur |
|---|---|
| **Nom** | `AppCloud-Trail` |
| **S3** | `appcloud-trail-logs-[COMPTE-ID]` |
| **Chiffrement SSE-KMS** | Activé |
| **Validation des fichiers** | Activé |
| **CloudWatch Logs** | Activé |
| **Événements** | Gestion (lecture + écriture) |

### 12.2 VPC Flow Logs

```
VPC → AppCloud-VPC → Journaux de flux → Créer
```

| Paramètre | Valeur |
|---|---|
| **Filtre** | Tout (acceptés + rejetés) |
| **Intervalle** | 1 minute |
| **Destination** | CloudWatch Logs → `/vpc/appcloud-flowlogs` |

> Les Flow Logs permettent de voir en temps réel quel trafic est accepté ou rejeté par les NACL et SG — outil indispensable pour diagnostiquer des problèmes de connectivité ou détecter des intrusions.

### 12.3 IAM — Rôle EC2

```
IAM → Rôles → Créer → Service AWS → EC2
```

| Politique | Usage |
|---|---|
| `CloudWatchAgentServerPolicy` | Métriques et logs |
| `AmazonSSMManagedInstanceCore` | Session Manager (alternative SSH) |

Nom : `AppCloud-EC2-Role` → attacher aux 3 instances via **Actions → Sécurité → Modifier le rôle IAM**.

### 12.4 Chiffrement EBS

```
EC2 → Paramètres → Paramètres de chiffrement EBS → Activer
```

### 12.5 Résumé sécurité

| Couche | Mécanisme | Détail |
|---|---|---|
| Réseau | VPC isolé | `10.0.0.0/16` |
| Réseau | NACL sans état | Règles explicites IN + OUT par sous-réseau |
| Réseau | Security Groups avec état | Règles par instance, références inter-SG |
| Réseau | Pas de route Internet (privé) | Tables de routage sans IGW |
| Applicatif | Headers HTTP sécurisés | X-Frame-Options, CSP, XSS-Protection (Nginx) |
| Applicatif | Utilisateur non-root Docker | `useradd appuser` dans Dockerfile |
| Applicatif | Validation + échappement XSS | Flask serveur + JS client |
| Données | Isolation BDD | SG-POSTGRES : IN 5432 depuis SG-BACKEND uniquement |
| Audit | CloudTrail | Toutes les actions API AWS |
| Audit | VPC Flow Logs | Tout le trafic réseau journalisé |
| Identité | IAM moindre privilège | Politiques minimales sur rôle EC2 |
| Chiffrement | EBS chiffré | Volumes chiffrés au repos |

---

## 13. Architecture finale récapitulative

```
┌──────────────────────────────────────────────────────────────────┐
│                      AWS Region eu-west-3                        │
│                                                                   │
│  ┌───────────────── VPC AppCloud (10.0.0.0/16) ───────────────┐  │
│  │                                                              │  │
│  │  ┌──────────── Sous-réseau Public (10.0.1.0/24) ─────────┐  │  │
│  │  │  NACL-Public                                           │  │  │
│  │  │  IN : 80, 443, 22(IP admin), 1024-65535               │  │  │
│  │  │  OUT: 443, 80, 5000→privé, 1024-65535        IGW ─────┼──┼──┼── Internet
│  │  │                                                        │  │  │
│  │  │  ┌──────────────────────────────────────────┐         │  │  │
│  │  │  │  EC2-WEB  IP pub: 15.x.x.x               │         │  │  │
│  │  │  │  SG-WEB IN: 80, 443, 22                  │         │  │  │
│  │  │  │  SG-WEB OUT: 443, 80, 5000→privé         │         │  │  │
│  │  │  │  🐳 Nginx (reverse proxy)                 │         │  │  │
│  │  │  └──────────────────────────────────────────┘         │  │  │
│  │  └────────────────────────────────────────────────────────┘  │  │
│  │                          │ :5000                              │  │
│  │  ┌───────── Sous-réseau Privé App (10.0.2.0/24) ──────────┐  │  │
│  │  │  NACL-Private-App  (pas de route Internet)              │  │  │
│  │  │  IN : 5000←public, 22←public, 1024-65535←db            │  │  │
│  │  │  OUT: 5432→db, 1024-65535→public                       │  │  │
│  │  │                                                        │  │  │
│  │  │  ┌──────────────────────────────────────────┐         │  │  │
│  │  │  │  EC2-BACKEND  IP privée: 10.0.2.x        │         │  │  │
│  │  │  │  SG-BACKEND IN: 5000(SG-WEB), 22         │         │  │  │
│  │  │  │  SG-BACKEND OUT: 5432→10.0.3.0/24        │         │  │  │
│  │  │  │  🐳 Python Flask + Gunicorn               │         │  │  │
│  │  │  └──────────────────────────────────────────┘         │  │  │
│  │  └────────────────────────────────────────────────────────┘  │  │
│  │                          │ :5432                              │  │
│  │  ┌───────── Sous-réseau Privé DB (10.0.3.0/24) ───────────┐  │  │
│  │  │  NACL-Private-DB  (isolation totale)                    │  │  │
│  │  │  IN : 5432←app    OUT: 1024-65535→app                  │  │  │
│  │  │                                                        │  │  │
│  │  │  ┌──────────────────────────────────────────┐         │  │  │
│  │  │  │  EC2-POSTGRES  IP privée: 10.0.3.x       │         │  │  │
│  │  │  │  SG-POSTGRES IN: 5432(SG-BACKEND)        │         │  │  │
│  │  │  │  SG-POSTGRES OUT: ∅ (aucune règle)       │         │  │  │
│  │  │  │  🐳 PostgreSQL 16                         │         │  │  │
│  │  │  └──────────────────────────────────────────┘         │  │  │
│  │  └────────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### Check-list finale

- [ ] VPC `AppCloud-VPC` créé (`10.0.0.0/16`) avec DNS activé
- [ ] 3 sous-réseaux créés dans la bonne zone
- [ ] IP publique auto activée sur le sous-réseau public **uniquement**
- [ ] Internet Gateway attaché au VPC
- [ ] Table de routage publique avec route `0.0.0.0/0 → IGW`
- [ ] Tables privées **sans** route Internet
- [ ] NACL-Public : règles OUT 443, 80, 5000, 1024-65535 ✅
- [ ] NACL-Private-App : SSH depuis `10.0.1.0/24` (pas depuis IP publique) ✅
- [ ] NACL-Private-DB : isolation totale ✅
- [ ] SG-WEB créé **en premier** avec OUT 443, 80, 5000 ✅
- [ ] SG-BACKEND référençant SG-WEB sur port 5000 ✅
- [ ] SG-POSTGRES référençant SG-BACKEND sur port 5432 ✅
- [ ] Key Pair SSH : `chmod 400` appliqué
- [ ] EC2-WEB avec User Data Docker, sous-réseau public, IP publique activée
- [ ] EC2-BACKEND et EC2-POSTGRES sans IP publique, User Data vide
- [ ] Docker vérifié sur les 3 instances (`cat /var/log/user-data.log`)
- [ ] SG temporaires (TEMP) créés et attachés aux 3 EC2 au lancement
- [ ] Route `0.0.0.0/0 → IGW` ajoutée à la table principale au lancement
- [ ] NACL privées ouvertes temporairement (sortant tout trafic)
- [ ] Docker vérifié sur les 3 instances via `/var/log/user-data.log`
- [ ] Démarrage dans l'ordre : Postgres → Backend → Web
- [ ] SG définitifs remplacés (SG-WEB, SG-BACKEND, SG-POSTGRES)
- [ ] NACL remises aux règles définitives restrictives
- [ ] Route `0.0.0.0/0 → IGW` supprimée de la table principale
- [ ] Isolation vérifiée : `curl google.com` échoue depuis EC2-BACKEND et EC2-POSTGRES
- [ ] Application accessible sur `http://IP_PUBLIQUE_EC2_WEB`
- [ ] Test isolation : Backend sans accès Internet confirmé
- [ ] CloudTrail activé
- [ ] VPC Flow Logs activés
- [ ] Rôle IAM `AppCloud-EC2-Role` attaché aux 3 instances
- [ ] Chiffrement EBS activé par défaut

---

*MA-IT CONSULTING — Mohamed*

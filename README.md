# Architecture Distribuée Fog Computing pour la Détection de Fraude Bancaire (ATM)

[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12-blue?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-green?logo=fastapi)](https://fastapi.tiangolo.com/)
[![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-Inference_%3C_1ms-blueviolet?logo=onnx)](https://onnxruntime.ai/)
[![Security](https://img.shields.io/badge/Security-mTLS%20%2B%20JWT%20HS256-red?logo=jsonwebtokens)](https://jwt.io/)
[![Architecture](https://img.shields.io/badge/Architecture-Star--Mesh_Fog_Computing-orange)](#architecture-système)

Ce projet implémente une **infrastructure distribuée multi-nœuds Fog Computing** (déployable sur 3 machines physiques ou en local) dédiée à la détection en temps réel (< 30 ms) de fraudes sur distributeurs automatiques de billets (**GAB / ATM**).

---

## Sommaire
- [Points Clés & Innovations](#points-clés--innovations)
- [Architecture Système](#architecture-système)
- [Arborescence du Projet](#arborescence-du-projet)
- [Sécurité & Confiance Zéro](#sécurité--confiance-zéro)
- [Résilience & Tolérance aux Pannes](#résilience--tolérance-aux-pannes)
- [Déploiement & Installation](#déploiement--installation)
  - [Option A : Démonstration Locale Rapide (1 PC)](#option-a--démonstration-locale-rapide-1-pc)
  - [Option B : Déploiement Réseau Réel (3 PC Physiques)](#option-b--déploiement-réseau-réel-3-pc-physiques)
- [Scénarios de Test & Démonstration](#scénarios-de-test--démonstration)
- [Pipeline Machine Learning (Recherche Offline)](#pipeline-machine-learning-recherche-offline)

---

## Points Clés & Innovations

1. **Ultra-Basse Latence (< 30 ms)** : Inférence IA optimisée avec **ONNX Runtime** (< 1 ms) exécutée directement à la périphérie du réseau (Fog), évitant les allers-retours lents vers le Cloud.
2. **Analyse Spatio-Temporelle Géodésique** : Détection des **voyages impossibles** inter-villes et intra-villes basée sur la formule de **Haversine** et les vitesses maximales autorisées.
3. **Architecture Maillée (Star-Mesh)** : Communication horizontale et directe entre les nœuds Fog (`A <-> B`, `A <-> C`, `B <-> C`) avec corrélation centralisée.
4. **Sécurité Militaire (Zero-Trust)** :
   - Chiffrement de bout en bout **HTTPS/TLS**.
   - Authentification mutuelle par certificats (**mTLS** avec autorité de certification racine interne).
   - Validation cryptographique inter-nœuds par tokens signés **JWT HS256**.
5. **Résilience & Haute Disponibilité** : En cas de panne ou de déconnexion du coordinateur (Fog C), Fog A et B basculent automatiquement en **mode dégradé local** (`local_fallback`) avec file d'attente SQLite (`offline_queue`) et **synchronisation automatique au rétablissement**.

---

## Architecture Système

```text
                        ┌─────────────────────────────────┐
                        │      Distributeur GAB / ATM     │
                        └────────────────┬────────────────┘
                                         │ 1. POST /transaction
                                         ▼
      ┌──────────────────────────────────────────────────────────────────┐
      │                      PC 1 : Nœud Fog A                           │
      │       Analyse Comportementale IA (Random Forest via ONNX)        │
      └──────────────┬───────────────────────────────────┬───────────────┘
                     │                                   │
      2a. /analyze   │                    2b. /submit_score│ (Score IA direct)
      (parallèle)    ▼                                   ▼
      ┌──────────────────────────────┐   3. /submit_geo  ┌──────────────────────────────┐
      │      PC 2 : Nœud Fog B       │──────────────────►│      PC 3 : Nœud Fog C       │
      │  Analyse Spatio-Temporelle   │   (Rapport géo)   │  Coordinateur & Décision     │
      │     (Formule de Haversine)   │                   │    (Corrélation & Audit)     │
      └──────────────▲───────────────┘                   └──────────────┬───────────────┘
                     │                                                  │
                     │           4. Broadcast décision finale           │
                     └──────────────────────────────────────────────────┴──► Décision GAB
                                   POST /receive_decision
```

### Rôles des Nœuds :
- **Fog A (PC 1)** : Point d'entrée pour le GAB. Calcule les 9 variables comportementales, prédit le score d'anomalie avec le modèle Random Forest ONNX, sollicite Fog B et transmet à Fog C.
- **Fog B (PC 2)** : Maintient l'historique de localisation des cartes (villes, automates, horodatages GPS). Calcule la vitesse de déplacement entre deux retraits successifs.
- **Fog C (PC 3)** : Réunit le score comportemental et le rapport spatio-temporel, tranche via le moteur de corrélation (`ALLOW`, `BLOCK`, `REVIEW`), stocke la décision dans la base d'audit SQLite et la diffuse en broadcast.

---

## Arborescence du Projet

```text
ATM-FRAUD-FROG/
│
├── certs/                             # Certificats mTLS (Root CA, nœuds A, B, C)
│   ├── ca.crt / ca.key                # Autorité de certification interne
│   ├── fog_a.crt / fog_a.key          # Certificat et clé privée Nœud A
│   ├── fog_b.crt / fog_b.key          # Certificat et clé privée Nœud B
│   └── fog_c.crt / fog_c.key          # Certificat et clé privée Nœud C
│
├── fog_a/                             # PC 1 : Nœud Fog A (Comportemental IA)
│   ├── app.py                         # API FastAPI (HTTPS, mTLS, JWT)
│   ├── inference.py                   # Moteur d'inférence ONNX Runtime (< 1 ms)
│   ├── features.py                    # Extraction des 9 features comportementales
│   ├── decision_engine.py             # Moteur de décision local de secours
│   ├── geo.py                         # Référentiel des automates & villes
│   ├── security.py                    # Validation TLS et tokens JWT
│   ├── config.json                    # Adresses IPs des pairs & seuils
│   └── artifacts/model.onnx           # Modèle Random Forest exporté (2.1 Mo)
│
├── fog_b/                             # PC 2 : Nœud Fog B (Spatio-Temporel)
│   ├── app.py                         # API FastAPI Fog B
│   ├── geo.py                         # Calcul Haversine & coordonnées GABs
│   ├── decision_engine.py             # Moteur local de repli
│   ├── security.py                    # Contrôle d'accès inter-nœuds
│   └── config.json                    # Configuration et seuils de vitesse
│
├── fog_c/                             # PC 3 : Nœud Fog C (Coordinateur & Audit)
│   ├── app.py                         # API FastAPI du coordinateur central
│   ├── decision_engine.py             # Algorithme de corrélation final
│   ├── security.py                    # Gestion des identités JWT
│   └── config.json                    # Configuration centrale
│
├── ml/                                # Pipeline Machine Learning Offline
│   ├── generate_dataset.py            # Générateur de dataset ATM (~74 000 transactions)
│   ├── train.py                       # Entraînement scikit-learn & optimisation coût
│   ├── evaluate.py                    # Évaluation Fog A seul
│   ├── evaluate_pipeline.py           # Évaluation comparative Fog A vs Pipeline (A+B+C)
│   ├── export_onnx.py                 # Export scikit-learn vers ONNX optimisé
│   ├── robustness.py                  # Tests de robustesse et drift
│   └── data/                          # Dataset synthétique réaliste
│
├── demo_3pc.py                        # Démo locale automatisée (orchestre les 3 nœuds)
├── demo_resilience.py                 # Démo de tolérance aux pannes (crash de Fog C)
├── test_reel.py                       # Suite de tests unitaires et d'intégration
├── show_db.py                         # Visualiseur interactif des bases SQLite
└── README.md                          # Documentation officielle du projet
```

---

## Sécurité & Confiance Zéro

Chaque requête transitant entre les nœuds Fog applique une triple protection :
1. **mTLS (Mutual TLS)** : Chaque serveur vérifie l'authenticité du certificat présenté par le client via le `ca.crt`.
2. **Tokens JWT HS256 à courte durée** : Chaque requête inter-nœuds porte un en-tête `Authorization: Bearer <token>` signé contenant l'identité de l'émetteur (`node_id`), l'identifiant de transaction (`tx_id`) et une expiration stricte (60 secondes).
3. **Contrôle d'accès basé sur le rôle** : Par exemple, l'endpoint `/receive_decision` sur Fog A et Fog B refuse toute requête qui ne provient pas expressément de `fog_c`.
4. **Analyse de Sécurité CI/CD (Trivy)** : Un workflow GitHub Actions ([.github/workflows/trivy.yml](.github/workflows/trivy.yml)) exécute automatiquement **Trivy** à chaque `push` ou `pull_request` pour détecter les vulnérabilités (CVEs), les secrets exposés et les mauvaises configurations.

---

## Résilience & Tolérance aux Pannes

Le système est conçu pour ne jamais interrompre l'expérience bancaire des clients :
- **Si Fog C tombe en panne** :
  - Fog A et Fog B détectent l'indisponibilité.
  - Le traitement bascule instantanément sur le moteur de secours local (`decision_source = local_fallback`).
  - La décision est enregistrée localement dans la table `offline_queue` (`synced = 0`).
- **Au retour de Fog C** :
  - Un thread d'arrière-plan détecte la reconnexion.
  - Toutes les transactions en attente sont synchronisées (`/sync_offline_decisions`) et historisées sur Fog C.

---

## Déploiement & Installation

### Prérequis
- Python 3.10 ou supérieur
- Modules requis : `fastapi`, `uvicorn`, `httpx`, `onnxruntime`, `numpy`, `pyjwt`, `cryptography`

```bash
git clone https://github.com/votre-compte/ATM-FRAUD-FROG.git
cd ATM-FRAUD-FROG
pip install -r ml/requirements.txt
```

---

### Option A : Démonstration Locale Rapide (1 PC)

Pour tester immédiatement l'ensemble de l'architecture sur une seule machine :
```powershell
python demo_3pc.py
```
Ce script configure automatiquement les ports locaux (`8001`, `8002`, `8003`), démarre les 3 nœuds en sous-processus et exécute les scénarios de test.

---

### Option B : Déploiement Réseau Réel (3 PC Physiques)

1. **Configurer les adresses IP** dans les fichiers `config.json` de chaque dossier :
   - `fog_a/config.json` : renseigner l'IP du PC 2 (`fog_b_url`) et du PC 3 (`fog_c_url`).
   - `fog_b/config.json` : renseigner l'IP du PC 1 (`fog_a_url`) et du PC 3 (`fog_c_url`).
   - `fog_c/config.json` : renseigner l'IP du PC 1 (`fog_a_url`) et du PC 2 (`fog_b_url`).

2. **Démarrer les nœuds** (ordre recommandé : C $\rightarrow$ B $\rightarrow$ A) :
   - **Sur PC 3** :
     ```bash
     cd fog_c && python app.py
     ```
   - **Sur PC 2** :
     ```bash
     cd fog_b && python app.py
     ```
   - **Sur PC 1** :
     ```bash
     cd fog_a && python app.py
     ```

---

## Scénarios de Test & Démonstration

Vous pouvez exécuter ces commandes directement dans votre terminal PowerShell pour tester les cas clés :

### 1. Transaction Normale (Attendu : `ALLOW`)
```powershell
python -c "
import httpx
tx = {'tx_id': 'TX_01', 'card_id': 'CARTE_01', 'amount': 100.0, 'timestamp': 1800000000, 'city': 'Tunis', 'atm_id': 'ATM_TUNIS_01'}
r = httpx.post('https://127.0.0.1:8001/transaction', json=tx, timeout=10, verify=False).json()
print('Decision:', r.get('decision'), '| Raison:', r.get('reason'))
"
```

### 2. Voyage Impossible (Attendu : `BLOCK`)
*Retrait 5 minutes après à Sfax (~270 km) avec la même carte :*
```powershell
python -c "
import httpx
tx = {'tx_id': 'TX_02', 'card_id': 'CARTE_01', 'amount': 150.0, 'timestamp': 1800000300, 'city': 'Sfax', 'atm_id': 'ATM_SFAX_01'}
r = httpx.post('https://127.0.0.1:8001/transaction', json=tx, timeout=10, verify=False).json()
print('Decision:', r.get('decision'), '| Raison:', r.get('reason'), '| Details:', r.get('details'))
"
```

### 3. Consultation des Tables et de l'Audit SQLite
Visualisez l'état des bases de données réparties à tout moment :
```powershell
python show_db.py
```

---

## Pipeline Machine Learning (Recherche Offline)

Le dossier `ml/` contient l'intégralité du cycle de recherche et de conception du modèle :

1. **Génération du Dataset (`generate_dataset.py`)** :
   - Simulation réaliste de ~74 000 transactions bancaires réparties sur 10 villes tunisiennes.
   - Modélisation de 4 typologies de fraudes : *Voyage impossible*, *Retraits en rafale (Burst)*, *Dépassement de plafond*, *Comportement anormal*.
2. **Entraînement avec Fonction de Coût Asymétrique (`train.py`)** :
   - Modèle : **Random Forest** calibré.
   - Pénalisation forte des Faux Négatifs (une fraude non détectée coûte beaucoup plus cher qu'une fausse alerte).
   - Optimisation du seuil de décision (`threshold = 0.03`).
3. **Export ONNX (`export_onnx.py`)** :
   - Conversion du pipeline Scikit-Learn en graphe d'opérations **ONNX**.
   - Réduction de la taille à **2.1 Mo** et inférence en moins de **1 ms** sans dépendance lourde à scikit-learn en production.

---

## Déploiement Conteneurisé (Docker Compose)

Le fichier [docker-compose.yml](docker-compose.yml) permet de lancer les 3 nœuds Fog (`fog_a`, `fog_b`, `fog_c`) dans des **conteneurs isolés** sur une seule machine :

```bash
docker compose up --build
```

**Avantages par rapport à `demo_3pc.py` :**
- **Isolation complète** : Chaque nœud possède son propre environnement Python et ses dépendances, contrairement à `demo_3pc.py` qui lance 3 processus locaux sur le même environnement.
- **Réseau virtuel dédié (`fog_net`)** : Simule fidèlement une architecture distribuée multi-machines sur un seul PC.
- **Portabilité & Reproductibilité** : Fonctionne de manière identique sur n'importe quel serveur ou poste de développement, et s'intègre directement avec **Trivy** pour l'analyse de sécurité des conteneurs.

---

## Déploiement Multi-Serveurs (Ansible)

Pour automatiser le déploiement sur 3 machines physiques ou virtuelles via SSH, utilisez le playbook Ansible :

```bash
ansible-playbook -i ansible/inventory.ini ansible/deploy.yml
```

- [ansible/inventory.ini](ansible/inventory.ini) : Définit les adresses IP et ports des 3 nœuds (`fog_a`, `fog_b`, `fog_c`).
- [ansible/deploy.yml](ansible/deploy.yml) : Installe Python/pip, copie le code et les certificats mTLS (`certs/`), puis installe les dépendances `requirements.txt` sur chaque serveur.

---

## Auteurs & Remerciements
Projet réalisé dans le cadre de la recherche sur les architectures distribuées Fog Computing sécurisées pour la prévention des fraudes bancaires temps réel.

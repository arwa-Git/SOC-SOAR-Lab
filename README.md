# 🛡️ SOC + SOAR Lab — Détection & Réponse automatisée aux incidents

> Home lab d'un **centre opérationnel de sécurité (SOC)** complet : de la collecte des logs Windows jusqu'à la **création automatique d'un cas d'incident**, en passant par la détection (règles personnalisées Wazuh) et l'enrichissement par *threat intelligence* — le tout mappé sur **MITRE ATT&CK**.

**Stack :** `Wazuh` · `Sysmon` · `Shuffle` · `TheHive` · `AbuseIPDB` · `VirusTotal` · `Discord` · `Kali Linux` · `VMware`

---

## 🗺️ Architecture & flux de données

Le schéma ci-dessous suit un **incident de bout en bout**, étape par étape (les numéros donnent l'ordre des échanges) :

```mermaid
flowchart TB
  KALI["🔴 Kali Linux<br/><i>Attaquant · 192.168.10.50</i>"]:::attacker
  WIN["🪟 Windows 10<br/><i>Agent Wazuh + Sysmon · .20</i>"]:::host
  WAZUH["🛡️ Wazuh Manager<br/><i>SIEM · 192.168.10.10</i>"]:::siem
  SHUFFLE["⚙️ Shuffle<br/><i>SOAR · 192.168.10.30</i>"]:::soar
  NET["🌐 Internet<br/><i>AbuseIPDB · VirusTotal</i>"]:::ext
  THEHIVE["📋 TheHive<br/><i>Gestion des cas · 192.168.10.30</i>"]:::soar
  DISCORD["💬 Discord"]:::ext
  ANALYST["👤 Analyste SOC"]:::analyst

  WIN -->|"1 . Envoi des logs"| WAZUH
  KALI -->|"1 . Attaque (brute force)"| WAZUH
  WAZUH -->|"2 . Alerte (webhook)"| SHUFFLE
  SHUFFLE -->|"3 . Enrichissement de l'IOC"| NET
  SHUFFLE -->|"4 . Création du cas"| THEHIVE
  SHUFFLE -->|"5 . Notification"| DISCORD
  DISCORD -->|"6 . Alerte de l'analyste"| ANALYST
  ANALYST -->|"7 . Investigation"| THEHIVE

  classDef attacker fill:#ffe0e0,stroke:#c0392b,color:#1f2328;
  classDef host fill:#e0ecff,stroke:#2980b9,color:#1f2328;
  classDef siem fill:#e0f5e8,stroke:#27ae60,color:#1f2328;
  classDef soar fill:#efe0f5,stroke:#8e44ad,color:#1f2328;
  classDef ext fill:#fff3d6,stroke:#d4a72c,color:#1f2328;
  classDef analyst fill:#eceff1,stroke:#607d8b,color:#1f2328;
```

---

## 📑 Sommaire

1. [Introduction](#1-introduction)
2. [Architecture et environnement](#2-architecture-et-environnement)
3. [Détection — Wazuh et Sysmon](#3-détection--wazuh-et-sysmon)
4. [Réponse automatisée — SOAR](#4-réponse-automatisée--soar)
5. [Couverture MITRE ATT&CK](#5-couverture-mitre-attck)
6. [Résultats](#6-résultats)
7. [Compétences démontrées](#7-compétences-démontrées)

---

## 1. Introduction

### 1.1 Vue d'ensemble

J'ai construit un **mini-SOC complet à partir de zéro** afin de **détecter** puis de **répondre automatiquement** à des attaques réalistes visant un poste Windows et un serveur Linux.

Le projet couvre toute la chaîne de valeur d'un analyste SOC :

- **Collecte & détection** — un SIEM (Wazuh) alimenté par la télémétrie Windows (Sysmon), avec **10 règles de détection personnalisées** mappées sur MITRE ATT&CK.
- **Simulation d'attaques** — depuis Kali Linux (brute force SSH/SMB, PowerShell malveillant, dump LSASS, persistance, reconnaissance, altération de l'antivirus…).
- **Réponse automatisée (SOAR)** — un pipeline Shuffle qui enrichit l'alerte (AbuseIPDB + VirusTotal), crée automatiquement un **cas dans TheHive** et notifie l'analyste sur **Discord**, **sans aucune action manuelle**.

### 1.2 Objectifs

- **Détecter** des techniques d'attaque réalistes grâce à des règles de corrélation personnalisées.
- **Automatiser la réponse** : de l'alerte brute à un cas d'incident enrichi, sans intervention humaine.
- **Enrichir** chaque alerte avec du renseignement sur les menaces (réputation d'IP, analyse multi-moteurs).
- **Documenter & cartographier** chaque détection sur le référentiel **MITRE ATT&CK**.

### 1.3 Cycle de vie d'un incident

De l'attaque jusqu'à la prise en charge par l'analyste, tout s'enchaîne **automatiquement** :

```mermaid
sequenceDiagram
  participant K as 🔴 Kali
  participant W as 🛡️ Wazuh
  participant S as ⚙️ Shuffle
  participant TI as 🌐 AbuseIPDB / VirusTotal
  participant TH as 📋 TheHive
  participant D as 💬 Discord
  participant A as 👤 Analyste
  K->>W: Attaque (brute force SSH)
  W->>W: Corrélation + règle déclenchée
  W->>S: Alerte via webhook
  S->>S: Filtre « brute force » ?
  S->>TI: Enrichissement de l'IP source
  TI-->>S: Réputation + score
  S->>TH: Création automatique du cas
  S->>D: Notification de l'incident
  D->>A: L'analyste est alerté
  A->>TH: Investigation du cas
```

---

## 2. Architecture et environnement

### 2.1 Réseau

Deux réseaux VMware : un réseau **isolé** (VMnet2, `192.168.10.0/24`) pour le lab, et du **NAT** (VMnet8) réservé à l'accès Internet des services d'enrichissement. Le schéma complet est en haut de ce document.

### 2.2 Machines virtuelles

| VM | IP (VMnet2) | Rôle |
|----|-------------|------|
| **Wazuh Manager** | `192.168.10.10` | SIEM — collecte, corrélation, alerting |
| **Windows 10** | `192.168.10.20` | Poste surveillé — agent Wazuh + Sysmon |
| **VM SOAR** | `192.168.10.30` | Shuffle (orchestration) + TheHive (gestion des cas) |
| **Kali Linux** | `192.168.10.50` | Machine d'attaque (red team) |

### 2.3 Stack technique

| Composant | Rôle |
|-----------|------|
| **Wazuh** | SIEM — collecte des logs, corrélation, règles de détection, alerting |
| **Sysmon** | Télémétrie Windows détaillée (process, registre, réseau…) |
| **Shuffle** | SOAR — orchestration & automatisation de la réponse |
| **TheHive** | Gestion des cas d'incident (*case management*) |
| **AbuseIPDB** | Enrichissement — réputation d'une IP source |
| **VirusTotal** | Enrichissement — analyse multi-moteurs d'une IP |
| **Discord** | Notification temps réel de l'analyste |
| **Kali Linux** | Simulation d'attaques (hydra, netexec…) |
| **VMware Workstation** | Virtualisation de l'ensemble du lab |

### 2.4 Mise en place (vue d'ensemble)

- **Wazuh Manager** déployé sur Ubuntu — collecte et corrélation centralisées, dashboard opérationnel.
- **Agent Wazuh** installé sur le poste Windows 10 et enrôlé auprès du manager → remontée automatique des logs.
- **Sysmon** installé sur le poste Windows (configuration modulaire) → télémétrie détaillée (création de process, ligne de commande, registre, réseau) transmise à Wazuh.
- **Règles personnalisées** ajoutées dans `local_rules.xml` côté manager, chacune mappée sur MITRE ATT&CK.
- **VM SOAR** : déploiement via **Docker** de **Shuffle** (orchestration) et **TheHive** (case management, avec Cassandra & Elasticsearch).

---

## 3. Détection — Wazuh et Sysmon

Avant de pouvoir détecter, il faut **collecter**. Un log brut parcourt toute une chaîne avant de devenir une alerte exploitable :

```mermaid
flowchart LR
  subgraph WIN["🪟 Poste Windows · 192.168.10.20"]
    direction TB
    EVT["Journaux Windows"]
    SYS["Sysmon<br/><i>télémétrie détaillée</i>"]
    AG["Agent Wazuh"]
    EVT --> AG
    SYS --> AG
  end
  subgraph MGR["🛡️ Wazuh Manager · 192.168.10.10"]
    direction TB
    DEC["Décodeurs<br/><i>parsing du log</i>"]
    RUL["Règles de corrélation<br/><i>built-in + 10 custom</i>"]
    ALR["🚨 Alerte<br/><i>niveau + MITRE ATT&CK</i>"]
    DEC --> RUL --> ALR
  end
  AG -->|"logs chiffrés"| DEC
  ALR -->|"webhook"| SOAR["⚙️ SOAR (Shuffle)"]
```

### 3.1 Règles de détection personnalisées

**10 règles custom** écrites pour détecter des techniques d'attaque concrètes, chacune mappée sur MITRE ATT&CK :

| Règle | Scénario détecté | MITRE ATT&CK | Niveau |
|:-----:|------------------|--------------|:------:|
| `100010` | Brute force SMB / SSH | T1110 | 10 |
| `100011` | Connexion réussie **après** brute force (compromission) | T1110 · T1078 | 14 |
| `100020` | PowerShell encodé (`-enc`, `FromBase64String`) | T1059.001 | 12 |
| `100021` | Downloader PowerShell (`IEX`, `DownloadString`) | T1059.001 · T1105 | 12 |
| `100030` | Accès à la mémoire de LSASS | T1003.001 | 14 |
| `100040` | Création de tâche planifiée (EID 4698) | T1053.005 | 10 |
| `100050` | Clé de registre `Run` (persistance) | T1547.001 | 12 |
| `100060` | Téléchargement d'outil (`certutil` / `bitsadmin`) | T1105 | 12 |
| `100070` | Rafale de reconnaissance (`net user`, `systeminfo`…) | T1087 · T1082 · T1016 | 12 |
| `100080` | Altération de Windows Defender | T1562.001 | 13 |

### 3.2 Construction des règles

Chaque règle vit dans le fichier `local_rules.xml` du manager. Elle s'ancre sur un **groupe d'événements Sysmon** (`if_group`) puis filtre les champs pertinents (image du process, ligne de commande, Event ID…) pour cibler précisément un comportement malveillant — plutôt qu'une signature fragile. Chaque règle a été **testée individuellement** en rejouant la technique correspondante.

*Exemple représentatif — détection d'un téléchargement via LOLBin (`certutil` / `bitsadmin`, T1105) :*

```xml
<group name="sysmon,attack,">
  <rule id="100060" level="12">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.image">certutil\.exe|bitsadmin\.exe</field>
    <field name="win.eventdata.commandLine">-urlcache|/transfer|-f</field>
    <description>Téléchargement d'outil via LOLBin</description>
    <mitre><id>T1105</id></mitre>
  </rule>
</group>
```

### 3.3 Exemples de détection

**Reconnaissance PowerShell** (`net user`, `systeminfo`…) détectée en direct — **règle `100070`** · *T1087 · T1082 · T1016* :

![Détection reconnaissance PowerShell](captures/03-powershell-recon.png)

**Téléchargement d'outil via LOLBin** (`bitsadmin`) — **règle `100060`** · *T1105* :

![Détection téléchargement LOLBin](captures/04-download-lolbin.png)

**Les règles custom qui se déclenchent** dans le dashboard Wazuh :

![Règles de la kill chain](captures/06-killchain-rules.png)

**Brute force puis connexion réussie** — la kill chain complète, détectée en **niveau 14** (compromission) — **règle `100011`** · *T1110 · T1078* :

![Kill chain niveau 14](captures/07-killchain-level14.png)

---

## 4. Réponse automatisée — SOAR

### 4.1 Le pipeline

Dès qu'une alerte de brute force remonte, le workflow Shuffle part **tout seul** :

```mermaid
flowchart LR
  A["🚨 Alerte Wazuh<br/>(brute force)"] --> B{"Filtre :<br/>description contient<br/>« brute force » ?"}
  B -->|Non| X["⏹️ Stop"]
  B -->|Oui| C["🌐 AbuseIPDB<br/>réputation IP"]
  C --> D["🦠 VirusTotal<br/>analyse IP"]
  D --> E["📋 TheHive<br/>création du cas"]
  E --> F["💬 Discord<br/>notification analyste"]
```

### 4.2 Intégrations

Le rôle du SOAR est de faire **dialoguer des outils qui ne se connaissent pas**. Chaque service (AbuseIPDB, VirusTotal, TheHive) expose une **API** protégée : il faut donc d'abord **générer une clé API** côté chaque service, et un **webhook** côté Discord. Ces identifiants sont ensuite **intégrés dans Shuffle** sous forme de nœuds HTTP authentifiés — chaque nœud du workflow appelle alors son service avec ses propres identifiants.

| Lien | Pourquoi | Mécanisme |
|------|----------|-----------|
| **Wazuh → Shuffle** | Déclencher le workflow dès qu'une alerte remonte | Module `<integration>` dans `ossec.conf` → l'alerte est poussée (POST JSON) vers le webhook Shuffle |
| **Shuffle → AbuseIPDB** | Connaître la réputation de l'IP source | Nœud HTTP `GET` + clé API (en-tête `Key`) |
| **Shuffle → VirusTotal** | Croiser l'IP avec une analyse multi-moteurs | Nœud HTTP `GET` + clé API (en-tête `x-apikey`) |
| **Shuffle → TheHive** | Créer et tracer le cas d'incident | Nœud HTTP `POST` (API REST) + clé API d'un compte de service |
| **Shuffle → Discord** | Alerter l'analyste en temps réel | Nœud HTTP `POST` vers le webhook d'un salon |

Voici le **workflow complet** dans Shuffle : le webhook reçoit l'alerte, la condition filtre, puis les quatre nœuds HTTP s'enchaînent automatiquement.

![Workflow Shuffle](captures/26-shuffle-workflow.png)

L'alerte Wazuh arrive bien dans Shuffle — l'intégration `ossec.conf → webhook` est fonctionnelle :

![Payload de l'alerte reçue par Shuffle](captures/28-shuffle-run-payload.png)

#### Préparation de TheHive

Pour que Shuffle puisse créer des cas automatiquement, TheHive doit d'abord être préparé. Trois éléments y sont créés, chacun avec un rôle précis :

- **Une organisation** — TheHive est **multi-tenant** : l'organisation isole les cas et les comptes du SOC dans un espace dédié.
- **Un compte analyste** — c'est l'identité **humaine** qui consulte, investigue et traite les cas au quotidien.
- **Un compte de service** (`shuffle@soc-lab.local`) — c'est l'identité **machine** utilisée par Shuffle : il porte la clé API qui autorise la **création automatique** des cas, sans jamais emprunter le compte de l'analyste.

![Organisation TheHive](captures/13-thehive-organisations.png)
![Comptes TheHive](captures/15-thehive-users.png)

### 4.3 Le filtre et sa robustesse

Le workflow ne traite que les alertes de **brute force**. Le filtre porte sur `rule.description` (contient « brute force ») et **non** sur un ID de règle codé en dur → plus **robuste**, car Wazuh peut émettre plusieurs IDs (`5712`, `5763`, `100010`…) pour une même attaque.

![Condition du workflow](captures/27-shuffle-condition.png)

Une alerte qui n'est **pas** du brute force est correctement **ignorée** (le filtre tient) :

![Test négatif du filtre](captures/19-shuffle-test-negatif.png)

### 4.4 Démonstration — 2 scénarios

Le pipeline a été validé sur **deux cas**, pour prouver à la fois qu'il tourne **de bout en bout** et que l'enrichissement a de la **valeur** :

#### 🅰️ Scénario A — attaque réelle depuis le lab (`192.168.10.50`)

**1 — Attaque** `hydra` lancée depuis Kali contre le serveur :

![Attaque hydra depuis Kali](captures/23-hydra-attack.png)

**2 — Détection** immédiate par Wazuh — **règle `5763`** (« sshd: brute force ») :

![Détection brute force dans Wazuh](captures/24-wazuh-bruteforce.png)
![Événement avec l'IP source](captures/25-wazuh-event-srcip.png)

**3 — Enrichissement** — l'IP est **privée** (`192.168.10.50`) → AbuseIPDB renvoie un score **0/100** (`usageType: Reserved`). C'est **normal et attendu** pour une IP interne : le pipeline tourne quand même de bout en bout.

![AbuseIPDB — IP interne](captures/34-scenarioA-abuseipdb.png)
![VirusTotal — IP interne](captures/35-scenarioA-virustotal.png)

**4 — Cas d'incident** créé automatiquement dans TheHive (`#5`, tags `T1110` · `SOAR-auto`) :

![Cas TheHive #5](captures/36-scenarioA-thehive.png)

#### 🅱️ Scénario B — IP malveillante réelle (`103.186.128.10`)

Le même pipeline, déclenché sur une **vraie IP malveillante**, pour montrer la **valeur** de l'enrichissement.

**1 — Alerte** Wazuh (**règle `5712`**) reçue par Shuffle :

![Alerte scénario B](captures/37-scenarioB-alerte.png)

**2 — Enrichissement** — AbuseIPDB **100/100** (1817 signalements, ISP indien) + VirusTotal (**8 moteurs** la jugent malveillante) :

![AbuseIPDB 100/100](captures/38-scenarioB-abuseipdb.png)
![VirusTotal 8 moteurs](captures/39-scenarioB-virustotal.png)

**3 — Cas d'incident** créé automatiquement (`#4`), avec le score d'enrichissement directement dans la description :

![Cas TheHive #4](captures/40-scenarioB-thehive.png)

#### ✅ Bilan

Les **deux cas** créés automatiquement dans TheHive :

![Les cas dans TheHive](captures/41-thehive-cases.png)

Les **deux notifications** reçues par l'analyste sur Discord :

![Notifications Discord](captures/42-discord-incidents.png)

> ✅ De l'attaque à la notification de l'analyste : **zéro action manuelle** — dans les deux scénarios.

---

## 5. Couverture MITRE ATT&CK

**12 techniques** sur **6 tactiques**, visualisées avec MITRE ATT&CK Navigator (le score correspond au niveau de sévérité Wazuh). Les techniques sont réparties sur deux vues :

![Couverture MITRE ATT&CK — vue 1](captures/31-mitre-navigator.png)
![Couverture MITRE ATT&CK — vue 2](captures/32-mitre-navigator-suite.png)

---

## 6. Résultats

- ✅ Pipeline de détection → réponse **100 % automatisé** et validé en conditions réelles.
- ✅ **0 compromission** sur l'incident de test (brute force SSH sur `root` → échec).
- ✅ Enrichissement multi-sources opérationnel, validé sur une **IP interne** (score 0 attendu) **et** une **IP malveillante réelle** (AbuseIPDB **100/100** + VirusTotal **8 moteurs**).
- ✅ Chaque détection documentée et mappée sur MITRE ATT&CK.

---

## 7. Compétences démontrées

- Déploiement & configuration d'un **SIEM** (Wazuh)
- Écriture de **règles de détection personnalisées**
- **Mapping MITRE ATT&CK** (techniques & sous-techniques)
- **Automatisation SOAR** (workflows, API REST, *threat intelligence*)
- **Gestion d'incidents** (TheHive, *case management*)
- **Simulation d'attaques** (red team de base : hydra, netexec)
- Analyse de **logs Windows / Sysmon**
- **Documentation** & **versionnement Git**

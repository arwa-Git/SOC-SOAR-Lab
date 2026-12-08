# 🛡️ Lab SOC + SOAR — Détection & Réponse automatisée aux incidents

> Laboratoire personnel (home lab) de **détection** et de **réponse automatisée** aux incidents de sécurité : de la collecte des logs jusqu'à la création automatique d'un cas d'incident, le tout mappé sur **MITRE ATT&CK**.

**Stack :** `Wazuh (SIEM)` · `Sysmon` · `Shuffle (SOAR)` · `TheHive` · `AbuseIPDB` · `VirusTotal` · `Discord` · `Kali Linux` · `VMware`

---

## 📌 Résumé du projet

J'ai construit un **mini-SOC complet** à partir de zéro afin de détecter puis de répondre automatiquement à des attaques réalistes visant un poste Windows et un serveur Linux.

Le projet couvre toute la chaîne de valeur d'un analyste SOC :

1. **Collecte & détection** — un SIEM (Wazuh) alimenté par la télémétrie Windows (Sysmon), avec **10 règles de détection personnalisées** écrites et mappées sur MITRE ATT&CK.
2. **Simulation d'attaques** — depuis Kali Linux (brute force SSH/SMB, exécution PowerShell, dump LSASS, persistance, reconnaissance, altération de l'antivirus…).
3. **Réponse automatisée (SOAR)** — un pipeline Shuffle qui enrichit l'alerte (AbuseIPDB + VirusTotal), crée automatiquement un **cas dans TheHive** et notifie l'analyste sur **Discord**, sans aucune action manuelle.

---

## 🏗️ Architecture du lab

Deux réseaux VMware : un réseau **isolé** (VMnet2) pour le lab, et du NAT (VMnet8) pour l'accès Internet des enrichissements.

```mermaid
graph TB
  subgraph NET["Réseau isolé — VMnet2 · 192.168.10.0/24"]
    KALI["🔴 Kali Linux<br/>192.168.10.50<br/><i>Attaquant</i>"]
    AGENT["🪟 Windows 10<br/>192.168.10.20<br/><i>Agent Wazuh + Sysmon</i>"]
    WAZUH["🛡️ Wazuh Manager<br/>192.168.10.10<br/><i>SIEM</i>"]
    SOAR["⚙️ VM SOAR<br/>192.168.10.30<br/><i>Shuffle + TheHive</i>"]
  end

  KALI -->|"Attaques (hydra, nxc…)"| AGENT
  KALI -->|"Brute force SSH"| WAZUH
  AGENT -->|"Logs & events"| WAZUH
  WAZUH -->|"Webhook alerte"| SOAR
  SOAR -->|"Notification"| DISCORD["💬 Discord"]
  SOAR -.->|"Enrichissement (NAT)"| EXT["🌐 AbuseIPDB · VirusTotal"]
```

| VM | IP (VMnet2) | Rôle |
|----|-------------|------|
| **Wazuh Manager** | `192.168.10.10` | SIEM — collecte, corrélation, alerting |
| **Windows 10** | `192.168.10.20` | Poste surveillé — agent Wazuh + Sysmon |
| **VM SOAR** | `192.168.10.30` | Shuffle (orchestration) + TheHive (gestion des cas) |
| **Kali Linux** | `192.168.10.50` | Machine d'attaque (red team) |

---

## 🧰 Stack technique

| Composant | Rôle |
|-----------|------|
| **Wazuh** | SIEM — collecte des logs, corrélation, règles de détection, alerting |
| **Sysmon** | Télémétrie Windows détaillée (création de process, registre, réseau…) |
| **Shuffle** | SOAR — orchestration & automatisation de la réponse |
| **TheHive** | Gestion des cas d'incident (case management) |
| **AbuseIPDB** | Enrichissement — réputation d'une IP source |
| **VirusTotal** | Enrichissement — analyse multi-moteurs d'une IP |
| **Discord** | Notification temps réel de l'analyste |
| **Kali Linux** | Simulation d'attaques (hydra, netexec…) |
| **VMware Workstation** | Virtualisation de l'ensemble du lab |

---

## 🎯 Scénarios d'attaque détectés (10 règles custom)

| Règle Wazuh | Scénario détecté | MITRE ATT&CK | Niveau |
|:-----------:|------------------|--------------|:------:|
| `100010` | Brute force SMB / SSH | T1110 | 10 |
| `100011` | Connexion réussie **après** brute force (compromission) | T1110 · T1078 | 14 |
| `100020` | Exécution PowerShell encodée (`-enc`, `FromBase64String`) | T1059.001 | 12 |
| `100021` | Downloader PowerShell (`IEX`, `DownloadString`) | T1059.001 · T1105 | 12 |
| `100030` | Accès à la mémoire de LSASS | T1003.001 | 14 |
| `100040` | Création de tâche planifiée (EID 4698) | T1053.005 | 10 |
| `100050` | Clé de registre `Run` (persistance) | T1547.001 | 12 |
| `100060` | Téléchargement d'outil (`certutil` / `bitsadmin`) | T1105 | 12 |
| `100070` | Rafale de reconnaissance (`net user`, `systeminfo`, `ipconfig`) | T1087 · T1082 · T1016 | 12 |
| `100080` | Altération de Windows Defender | T1562.001 | 13 |

> Règles de support : `100031` (tuning LSASS), `100071` (base reconnaissance), `100090` (détection EICAR).

---

## ⚙️ Pipeline SOAR — réponse automatisée

Dès qu'une alerte de brute force remonte, le workflow part **tout seul** :

```mermaid
flowchart LR
  A["🚨 Alerte Wazuh<br/>(brute force)"] --> B{"Filtre :<br/>description contient<br/>« brute force » ?"}
  B -->|Non| X["⏹️ Stop"]
  B -->|Oui| C["🌐 AbuseIPDB<br/>réputation IP"]
  C --> D["🦠 VirusTotal<br/>analyse IP"]
  D --> E["📋 TheHive<br/>création du cas"]
  E --> F["💬 Discord<br/>notification analyste"]
```

**Détails clés :**
- Le filtre porte sur `rule.description` (contient « brute force ») et **non** sur un ID de règle codé en dur → plus robuste, car Wazuh peut émettre plusieurs IDs pour une même attaque.
- Le cas TheHive est enrichi : score AbuseIPDB, détections VirusTotal, ISP, pays.
- Validé de bout en bout avec une **vraie attaque hydra** depuis Kali → cas créé + notif Discord, **sans aucune action manuelle**.

---

## 🗺️ Couverture MITRE ATT&CK

**12 techniques** sur **6 tactiques**, visualisées avec MITRE ATT&CK Navigator (score = niveau de sévérité Wazuh).

➡️ Fichier : [`mitre/attack-navigator-layer.json`](mitre/attack-navigator-layer.json) — à importer dans [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/).

![Couverture MITRE ATT&CK — Navigator](captures/31-mitre-navigator.png)

---

## 📊 Résultats

- ✅ Pipeline de détection → réponse **100 % automatisé** et validé en conditions réelles.
- ✅ **0 compromission** sur l'incident de test (brute force SSH sur `root` → 12 tentatives, échec).
- ✅ Enrichissement multi-sources opérationnel (AbuseIPDB 100/100 + VirusTotal sur IP malveillante réelle).
- ✅ Chaque détection documentée et mappée sur MITRE ATT&CK.

---

## 📁 Structure du dépôt

```
soc-soar-lab/
├── README.md                ← ce fichier (la vitrine)
├── rapport-soc-lab.html     ← rapport complet du projet (10 sections)
├── guide-soar.html          ← guide d'installation SOAR
├── detection-rules/         ← les 10 règles Wazuh custom
├── soar-workflow/           ← le workflow Shuffle (export JSON, sans secrets)
├── mitre/                   ← la couche ATT&CK Navigator
├── reports/                 ← rapport d'incident + playbook (exports)
└── captures/                ← captures d'écran (preuves)
```

---

## 📄 Livrables

| Livrable | Description |
|----------|-------------|
| **Rapport complet du projet** | [`rapport-soc-lab.html`](rapport-soc-lab.html) — le projet de A à Z en 10 sections (architecture, construction, tests, kill chain, 10 règles, leçons). |
| **Guide d'installation SOAR** | [`guide-soar.html`](guide-soar.html) — déploiement de la VM SOAR, TheHive & Shuffle, tests de bout en bout. |
| **Rapport d'incident** `INC-2026-1207-01` | Analyse complète d'un incident de brute force SSH (chronologie, détection, MITRE, réponse, recommandations). |
| **Playbook** `PB-SSH-BRUTEFORCE-01` | Runbook du workflow SOAR (étapes, interprétation des scores, actions analyste, gestion des erreurs). |
| **Couche ATT&CK Navigator** | Visualisation de la couverture de détection. |

---

## 🧠 Compétences démontrées

- Déploiement & configuration d'un **SIEM** (Wazuh)
- Écriture de **règles de détection personnalisées**
- **Mapping MITRE ATT&CK** (techniques & sous-techniques)
- **Automatisation SOAR** (workflows, API REST, enrichissement par renseignement sur les menaces)
- **Gestion d'incidents** (TheHive, rapport, playbook)
- **Simulation d'attaques** (red team de base : hydra, netexec)
- Analyse de **logs Windows / Sysmon**
- **Documentation** & **versionnement Git**

---

## 📚 Ce que j'ai appris

Quelques points de débogage marquants (détaillés dans le [rapport complet](rapport-soc-lab.html), section 08) :

- **`if_group` plutôt que `decoded_as`** : ancrer une règle sur le groupe `sysmon` au lieu du décodeur brut — une bonne règle s'appuie sur le travail déjà fait par Wazuh.
- **Le contexte administrateur compte** : `certutil`, `schtasks`, `Set-MpPreference` exigent une session élevée, sinon aucune alerte.
- **Backslashes doublés** : Wazuh stocke les chemins de registre avec `\\` doublés → le regex devait utiliser `\\+`.
- **Filtre SOAR robuste** : filtrer sur la description de l'alerte plutôt que sur un ID de règle codé en dur.
- **La défense qui marche** : la protection LSA bloque le dump LSASS, l'ASR bloque `certutil` — ce ne sont pas des bugs, ce sont des contrôles de sécurité efficaces.

---

## 👤 Auteur

**Arwa LAOUINI** — Analyste SOC junior
🔗 LinkedIn : `<ton-lien-linkedin>`

---

## ⚠️ Note de sécurité

Ce dépôt **ne contient aucun secret**. Les clés API (AbuseIPDB, VirusTotal), le webhook Discord et les mots de passe ont été remplacés par des placeholders (`<TON_API_KEY>`). Voir [`.gitignore`](.gitignore) et [`soar-workflow/README.md`](soar-workflow/README.md).

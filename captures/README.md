# 📸 Captures d'écran (preuves)

Captures rangées dans l'ordre du projet : **détection → réponse automatisée (SOAR) → couverture MITRE ATT&CK**. Chaque capture illustre un résultat concret du lab.

## 🧱 Détection (Wazuh / Sysmon)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `03-powershell-recon.png` | Détection de reconnaissance PowerShell (règle `100070`) |
| `04-download-lolbin.png` | Détection de téléchargement LOLBin (règle `100060`, `bitsadmin`) |
| `06-killchain-rules.png` | Les règles de détection personnalisées qui se déclenchent |
| `07-killchain-level14.png` | Kill chain — compromission détectée en niveau 14 (règle `100011`) |

## ⚙️ Intégrations & SOAR

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `26-shuffle-workflow.png` | Le workflow Shuffle et ses exécutions |
| `28-shuffle-run-payload.png` | Détail d'une exécution — alerte Wazuh reçue par Shuffle |
| `27-shuffle-condition.png` | Le filtre : `rule.description` contient « brute force » |
| `19-shuffle-test-negatif.png` | Robustesse du filtre : une alerte hors brute force n'enclenche pas la réponse |
| `13-thehive-organisations.png` | TheHive — organisation (multi-tenancy) |
| `15-thehive-users.png` | TheHive — comptes (analyste + compte de service Shuffle) |

## 🅰️ Démonstration — Scénario A : IP interne (`192.168.10.50`)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `23-hydra-attack.png` | Attaque brute force `hydra` depuis Kali |
| `24-wazuh-bruteforce.png` | Dashboard Wazuh — détection du brute force (règle `5763`) |
| `25-wazuh-event-srcip.png` | Détail de l'évènement — IP source `192.168.10.50` |
| `34-scenarioA-abuseipdb.png` | AbuseIPDB — IP privée, score `0/100` (attendu) |
| `35-scenarioA-virustotal.png` | VirusTotal — IP interne |
| `36-scenarioA-thehive.png` | Cas TheHive `#5` créé automatiquement |

## 🅱️ Démonstration — Scénario B : IP malveillante réelle (`103.186.128.10`)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `37-scenarioB-alerte.png` | Alerte Wazuh (règle `5712`) reçue par Shuffle |
| `38-scenarioB-abuseipdb.png` | AbuseIPDB — score `100/100` (1817 signalements) |
| `39-scenarioB-virustotal.png` | VirusTotal — 8 moteurs malveillants |
| `40-scenarioB-thehive.png` | Cas TheHive `#4` créé automatiquement |

## ✅ Bilan

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `41-thehive-cases.png` | Les deux cas créés automatiquement dans TheHive (`#4` et `#5`) |
| `42-discord-incidents.png` | Les deux notifications reçues par l'analyste sur Discord |

## 🗺️ Couverture MITRE ATT&CK

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `31-mitre-navigator.png` | Couverture ATT&CK Navigator — vue 1 |
| `32-mitre-navigator-suite.png` | Couverture ATT&CK Navigator — vue 2 |

# 📸 Captures d'écran (preuves)

**35 captures** rangées dans l'ordre de l'histoire du projet : détection → construction du SOAR → test final de l'incident → couverture MITRE. Utilisées dans le README principal **et** dans `rapport-soc-lab.html`.

## 🧱 Partie détection (01-07)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `01-baseline.png` | Dashboard Wazuh — état initial |
| `02-mitre-overview.png` | Vue MITRE ATT&CK dans Wazuh (39 évènements mappés) |
| `03-powershell-recon.png` | Reconnaissance PowerShell (règles 100070/100071) |
| `04-download-lolbin.png` | Téléchargement LOLBin (règle 100060, bitsadmin) |
| `05-bruteforce-events.png` | Échecs en rafale puis connexion réussie |
| `06-killchain-rules.png` | Vue d'ensemble des règles custom |
| `07-killchain-level14.png` | Kill chain — compromission niveau 14 (100011) |

## 🔧 Partie SOAR — construction & débogage (08-22)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `08-reseau-thehive-inaccessible.png` | Problème réseau — TheHive inaccessible (`:9000`, NAT Docker) |
| `09-reseau-shuffle-inaccessible.png` | Problème réseau — Shuffle inaccessible (`:3443`) |
| `10-node-abuseipdb.png` | Nœud AbuseIPDB — succès 200 (réputation IP) |
| `11-node-virustotal.png` | Nœud VirusTotal — analyse de l'IP (last_analysis_stats) |
| `12-node-thehive-bug-timeout.png` | Nœud TheHive — bug « ValueError: timeout 0 » (avant correctif) |
| `13-thehive-organisations.png` | TheHive — organisations `admin` / `SOC-Lab` (multi-tenancy) |
| `14-node-thehive-case-201.png` | Nœud TheHive — cas créé (HTTP 201) |
| `15-thehive-users.png` | TheHive — utilisateurs (admin, arwa-admin, shuffle) |
| `16-thehive-case1.png` | TheHive — cas #1 visible via le compte `arwa-admin` |
| `17-node-discord-204.png` | Nœud Discord — succès 204 (webhook) |
| `18-discord-cas2.png` | Notification Discord — cas #2 |
| `19-shuffle-test-negatif.png` | Test négatif — règle 2502 → nœuds **SKIPPED** (le filtre marche) |
| `20-discord-cas3.png` | Notification Discord — cas #3 |
| `21-thehive-case4-malveillante.png` | Cas #4 — IP malveillante réelle 103.186.128.10 (AbuseIPDB 100/100, VT 8) |
| `22-discord-cas4-malveillante.png` | Notification Discord — cas #4 (IP malveillante) |

## ⚙️ Partie SOAR — test final de bout en bout (23-30)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `23-hydra-attack.png` | Attaque hydra depuis Kali (`ssh://192.168.10.10`) |
| `24-wazuh-bruteforce.png` | Dashboard Wazuh — règles 5760 / **5763** (brute force) / 2502 |
| `25-wazuh-event-srcip.png` | Détail de l'évènement — `data.srcip 192.168.10.50`, port 40232 |
| `26-shuffle-workflow.png` | Le workflow Shuffle + ses exécutions (`0 + 4 = 4`) |
| `27-shuffle-condition.png` | Le filtre : `rule.description` **contient** « brute force » |
| `28-shuffle-run-payload.png` | Détail d'une exécution — payload « WAZUH Alert » reçu |
| `29-thehive-case5.png` | Cas TheHive **#5** créé automatiquement (tags T1110, SOAR-auto) |
| `30-discord-cas5.png` | Notification Discord — cas #5 (règle 5763) |

## 🗺️ Partie MITRE ATT&CK (31-35)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `31-mitre-navigator.png` | ATT&CK Navigator **sous-techniques dépliées** (12 techniques) — *à privilégier* |
| `32-mitre-navigator-suite.png` | Navigator déplié (suite — LSASS, Valid Accounts…) |
| `33-navigator-upgrade-dialog.png` | *(extra)* Pop-up de version ATT&CK v15 → v20 |
| `34-navigator-collapsed.png` | *(extra)* Vue repliée (6 techniques visibles) |
| `35-navigator-collapsed-2.png` | *(extra)* Vue repliée (suite) |

> 💡 Les 3 captures `33-35` sont des « extras ». Pour la couverture MITRE, privilégie `31-mitre-navigator.png`.

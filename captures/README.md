# 📸 Captures d'écran (preuves)

Captures rangées dans l'ordre du projet : **détection → réponse automatisée (SOAR) → couverture MITRE ATT&CK**. Chaque capture illustre un résultat concret du lab.

## 🧱 Détection (Wazuh / Sysmon)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `01-baseline.png` | Dashboard Wazuh — état initial |
| `02-mitre-overview.png` | Vue MITRE ATT&CK dans Wazuh (évènements mappés) |
| `03-powershell-recon.png` | Détection de reconnaissance PowerShell (règle 100070) |
| `04-download-lolbin.png` | Détection de téléchargement LOLBin (règle 100060, `bitsadmin`) |
| `05-bruteforce-events.png` | Échecs d'authentification en rafale puis connexion réussie |
| `06-killchain-rules.png` | Vue d'ensemble des règles de détection personnalisées |
| `07-killchain-level14.png` | Kill chain — compromission détectée en niveau 14 (règle 100011) |

## ⚙️ Réponse automatisée (SOAR)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `10-node-abuseipdb.png` | Enrichissement AbuseIPDB — réputation de l'IP source |
| `11-node-virustotal.png` | Enrichissement VirusTotal — analyse de l'IP |
| `13-thehive-organisations.png` | TheHive — organisations (multi-tenancy) |
| `14-node-thehive-case-201.png` | Création automatique du cas TheHive (HTTP 201) |
| `15-thehive-users.png` | TheHive — gestion des utilisateurs |
| `16-thehive-case1.png` | Cas d'incident créé dans TheHive |
| `17-node-discord-204.png` | Notification Discord envoyée (webhook, HTTP 204) |
| `18-discord-cas2.png` | Notification Discord — cas d'incident |
| `19-shuffle-test-negatif.png` | Robustesse du filtre : une alerte hors brute force n'enclenche pas la réponse (nœuds non exécutés) |
| `20-discord-cas3.png` | Notification Discord — cas d'incident |
| `21-thehive-case4-malveillante.png` | Cas sur une **IP malveillante réelle** (AbuseIPDB 100/100, VirusTotal 8) |
| `22-discord-cas4-malveillante.png` | Notification Discord — IP malveillante |

## 🎯 Test de bout en bout (attaque → cas automatique)

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `23-hydra-attack.png` | Attaque brute force `hydra` depuis Kali (`ssh://192.168.10.10`) |
| `24-wazuh-bruteforce.png` | Dashboard Wazuh — détection du brute force (règle 5763) |
| `25-wazuh-event-srcip.png` | Détail de l'évènement — IP source `192.168.10.50` |
| `26-shuffle-workflow.png` | Le workflow Shuffle et ses exécutions |
| `27-shuffle-condition.png` | Le filtre : `rule.description` contient « brute force » |
| `28-shuffle-run-payload.png` | Détail d'une exécution — alerte Wazuh reçue |
| `29-thehive-case5.png` | Cas TheHive créé **automatiquement** (tags T1110, SOAR-auto) |
| `30-discord-cas5.png` | Notification Discord du cas automatique |

## 🗺️ Couverture MITRE ATT&CK

| Fichier | Ce qu'elle montre |
|---------|-------------------|
| `31-mitre-navigator.png` | Couverture ATT&CK Navigator — 12 techniques, sous-techniques dépliées |
| `32-mitre-navigator-suite.png` | Couverture ATT&CK Navigator (suite) |

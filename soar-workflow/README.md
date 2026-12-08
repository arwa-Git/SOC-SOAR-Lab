# ⚙️ Workflow SOAR (Shuffle)

Ce dossier contient le **workflow Shuffle** qui automatise la réponse aux alertes de brute force.

## 📥 Comment exporter ton workflow depuis Shuffle

Dans l'interface Shuffle :
1. Ouvre ton workflow.
2. Menu (⋮ ou « Export ») → **Export workflow** → tu obtiens un fichier `.json`.
3. Place-le ici sous le nom `soar-workflow.json`.

## ⚠️ AVANT de committer — retire tes secrets !

L'export Shuffle peut contenir tes **clés API** et ton **webhook Discord**. Avant de l'ajouter au dépôt, remplace-les par des placeholders :

| Secret | Remplacer par |
|--------|---------------|
| Clé API AbuseIPDB | `<ABUSEIPDB_API_KEY>` |
| Clé API VirusTotal | `<VIRUSTOTAL_API_KEY>` |
| Clé API TheHive | `<THEHIVE_API_KEY>` |
| Webhook Discord | `<DISCORD_WEBHOOK_URL>` |

> 💡 Ouvre le `.json` dans un éditeur, fais Rechercher/Remplacer, puis vérifie une dernière fois qu'il ne reste aucune clé réelle.

## 🔗 Étapes du workflow

```
Webhook (alerte Wazuh)
  └─ Filtre : description contient « brute force » ?
       └─ AbuseIPDB (réputation IP)
            └─ VirusTotal (analyse IP)
                 └─ TheHive (création du cas enrichi)
                      └─ Discord (notification analyste)
```

**Fichiers à ajouter ici :**
- [ ] `soar-workflow.json` *(sans secrets !)*

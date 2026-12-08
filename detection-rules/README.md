# 🔍 Règles de détection Wazuh (custom)

Ce dossier contient les **10 règles de détection personnalisées** écrites pour ce lab, mappées sur MITRE ATT&CK.

## 📥 Comment exporter tes règles depuis le Wazuh Manager

Sur la VM Wazuh Manager (`192.168.10.10`), les règles locales se trouvent dans :

```
/var/ossec/etc/rules/local_rules.xml
```

Récupère ce fichier et place-le ici sous le nom `local_rules.xml`.

> 💡 Tu peux aussi le copier avec `scp` ou l'ouvrir et coller son contenu.

## 📋 Récapitulatif des règles

| Règle | Scénario | MITRE |
|:-----:|----------|-------|
| `100010` | Brute force SMB / SSH | T1110 |
| `100011` | Connexion réussie après brute force | T1078 |
| `100020` | PowerShell encodé | T1059.001 |
| `100021` | Downloader PowerShell | T1059.001 · T1105 |
| `100030` | Accès mémoire LSASS | T1003.001 |
| `100040` | Tâche planifiée | T1053.005 |
| `100050` | Clé de registre Run | T1547.001 |
| `100060` | certutil / bitsadmin | T1105 |
| `100070` | Rafale de reconnaissance | T1087 · T1082 · T1016 |
| `100080` | Altération de Defender | T1562.001 |

**Fichiers à ajouter ici :**
- [ ] `local_rules.xml`

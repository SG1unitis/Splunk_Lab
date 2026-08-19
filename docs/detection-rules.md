# Documentation des règles de détection — Lab Splunk Builder

**Version :** 1.0  
**Date :** 17 août 2026  
**Périmètre :** règles réellement conçues et validées dans le Lab Splunk Builder  
**Statut général :** validations fonctionnelles en laboratoire ; tuning production non réalisé

---

## 1. Objectif du document

Ce document formalise les trois détections développées dans le lab Splunk Builder.

L’objectif n’est pas de présenter des règles comme « prêtes pour la production », mais de documenter une démarche complète :

```text
besoin de détection
    ↓
télémétrie nécessaire
    ↓
normalisation CIM
    ↓
recherche SPL
    ↓
test positif
    ↓
test négatif
    ↓
mapping MITRE ATT&CK
    ↓
limites / faux positifs potentiels
    ↓
tuning futur
```

Les trois détections ont été déclenchées avec succès dans le lab.

---

# 2. Environnement et prérequis communs

## 2.1 Sources disponibles

DC01 transmet vers SPLUNK01 :

- Windows Security ;
- Microsoft Sysmon ;
- Microsoft-Windows-PowerShell/Operational.

Les événements sont stockés dans :

```text
index=windows
```

## 2.2 Normalisation

Les recherches de détection utilisent les Data Models CIM :

- `Endpoint.Processes`
- `Authentication.Authentication`

Les champs utilisés ont été validés avant la création des règles.

### Endpoint / Processes

Champs utiles :

```text
Processes.dest
Processes.user
Processes.parent_process_name
Processes.process_name
Processes.process
```

### Authentication

Champs utiles :

```text
Authentication.action
Authentication.user
Authentication.src
Authentication.dest
```

## 2.3 Principe de qualité

Une règle n’est exploitable que si la donnée nécessaire existe réellement.

Avant de diagnostiquer la règle elle-même, vérifier :

1. que l’événement source existe ;
2. que `host`, `source` et `sourcetype` sont cohérents ;
3. que les champs nécessaires sont extraits ;
4. que le mapping CIM fonctionne ;
5. que la recherche de base retourne les événements attendus.

---

# 3. Tableau de synthèse

| ID | Détection | Source principale | Résultat lab | Niveau configuré |
|---|---|---|---|---|
| DET-001 | PowerShell Encoded Command | Sysmon / Endpoint.Processes | Test positif + négatif validés, alerte déclenchée | Medium |
| DET-002 | Brute force Authentication | Windows Security / Authentication | Seuil atteint et alerte déclenchée | Medium |
| DET-003 | Explorer spawning command interpreter | Sysmon / Endpoint.Processes | Test positif + négatif validés, déclenchement confirmé | Non consigné |

Toutes les règles restent à considérer comme :

> **Lab validated — production tuning required**

---

# 4. DET-001 — PowerShell Encoded Command

## 4.1 Objectif

Détecter l’exécution de `powershell.exe` lorsqu’un argument de ligne de commande correspondant à une forme abrégée ou complète de `EncodedCommand` est utilisé avec une chaîne ressemblant à du Base64.

L’usage d’une commande encodée n’est pas intrinsèquement malveillant, mais il constitue un signal intéressant lorsque PowerShell est utilisé pour masquer le contenu exécuté.

---

## 4.2 Télémétrie nécessaire

### Source

Process creation Windows / Sysmon, normalisée dans :

```text
Endpoint.Processes
```

### Champs nécessaires

```text
dest
user
parent_process_name
process_name
process
```

La détection dépend particulièrement de la disponibilité de la **ligne de commande complète** dans `process`.

---

## 4.3 Recherche SPL utilisée dans le lab

```spl
| tstats count min(_time) AS firstTime max(_time) AS lastTime
  from datamodel=Endpoint.Processes
  where Processes.process_name="powershell.exe"
  by Processes.dest Processes.user Processes.parent_process_name Processes.process_name Processes.process
| rename "Processes.*" AS *
| where match(process,"(?i)(?:^|\s)-(?:e|en|enc|enco|encodedcommand)\s+[A-Za-z0-9+/=]{5,}")
| convert ctime(firstTime) ctime(lastTime)
| table firstTime lastTime dest user parent_process_name process_name process count
```

---

## 4.4 Logique de détection

La recherche effectue successivement :

1. interrogation du Data Model `Endpoint.Processes` ;
2. sélection de `powershell.exe` ;
3. conservation de la ligne de commande ;
4. recherche d’un argument :
   - `-e`
   - `-en`
   - `-enc`
   - `-enco`
   - `-encodedcommand`
5. vérification qu’une chaîne compatible avec le format Base64 suit l’argument ;
6. restitution du contexte processus.

---

## 4.5 Test positif réalisé

Un lancement PowerShell contrôlé avec :

```text
-EncodedCommand
```

a été généré dans le lab.

### Résultat

```text
Événement généré       ✅
Événement Sysmon reçu  ✅
Mapping CIM            ✅
Recherche SPL          ✅
Alerte déclenchée      ✅
```

---

## 4.6 Test négatif réalisé

Un lancement PowerShell normal, sans `EncodedCommand`, a été utilisé comme contrôle négatif.

### Résultat attendu et observé

```text
PowerShell normal → pas de déclenchement par cette logique
```

Ce test fournit une première baseline fonctionnelle.

---

## 4.7 Configuration de l’alerte

Nom utilisé :

```text
PowerShell Encoded Command
```

Configuration consignée dans le lab :

```text
Exécution      toutes les 5 minutes
Fenêtre        5 minutes
Sévérité       Medium
```

Le déclenchement réel a été confirmé.

---

## 4.8 MITRE ATT&CK

### Mapping principal

```text
T1059.001 — Command and Scripting Interpreter: PowerShell
T1027.010 — Obfuscated Files or Information: Command Obfuscation
```

Le parent `T1027 — Obfuscated Files or Information` décrit la famille générale ; `T1027.010` est le mapping plus précis pour l’obfuscation de commandes.

---

## 4.9 Faux positifs potentiels

**Non observés comme faux positifs dans le test du lab.**

Situations légitimes à vérifier en environnement réel :

- scripts d’administration ;
- outils de déploiement ;
- automatisations utilisant volontairement `EncodedCommand` ;
- logiciels d’entreprise lançant PowerShell de manière encodée.

Ces cas sont des **hypothèses de tuning production**, pas des faux positifs mesurés dans le lab.

---

## 4.10 Limites connues

La recherche du lab :

- cible explicitement `powershell.exe` ;
- ne couvre pas nécessairement `pwsh.exe` ;
- dépend de la présence de la ligne de commande ;
- recherche certaines variantes de `EncodedCommand`, pas toutes les techniques d’obfuscation PowerShell ;
- ne décode pas le contenu ;
- ne détermine pas si le contenu encodé est effectivement malveillant.

### Conséquence

La règle indique :

> « PowerShell utilise une commande encodée correspondant à notre motif »

et non :

> « Une attaque PowerShell est confirmée ».

---

## 4.11 Tuning futur

À réaliser seulement à partir de données réelles :

- mesurer le volume de déclenchements ;
- identifier les parents habituels ;
- identifier les comptes ou outils d’administration légitimes ;
- étudier `pwsh.exe` si présent ;
- corréler éventuellement avec :
  - processus parent inhabituel ;
  - connexion réseau ;
  - téléchargement ;
  - création de fichier ;
  - contenu 4104.

Aucune whitelist artificielle n’a été ajoutée dans le lab.

---

## 4.12 Non-régression minimale

Après modification de la règle :

### Test positif

Une commande contrôlée avec `EncodedCommand` doit toujours être détectée.

### Test négatif

Une commande PowerShell normale doit rester hors résultat.

---

# 5. DET-002 — Brute force Authentication

## 5.1 Objectif

Détecter une répétition d’échecs d’authentification regroupés par utilisateur, source et destination.

---

## 5.2 Télémétrie nécessaire

### Source

Windows Security, normalisé dans :

```text
Authentication.Authentication
```

### Champs nécessaires

```text
action
user
src
dest
```

La règle repose sur :

```text
Authentication.action="failure"
```

---

## 5.3 Recherche SPL utilisée dans le lab

```spl
| tstats count
  from datamodel=Authentication.Authentication
  where Authentication.action="failure"
  by Authentication.user Authentication.src Authentication.dest
| where count >= 5
| rename "Authentication.*" AS *
| sort - count
```

---

## 5.4 Logique de détection

La recherche :

1. interroge les authentifications normalisées ;
2. conserve uniquement les échecs ;
3. regroupe par :
   - utilisateur ;
   - source ;
   - destination ;
4. compte les échecs ;
5. remonte les groupes atteignant au moins cinq événements.

Le seuil configuré dans le lab est :

```text
count >= 5
```

---

## 5.5 Test positif réalisé

Des échecs contrôlés ont été générés avec un utilisateur inexistant.

### Résultat

```text
Échecs Security produits       ✅
Mapping Authentication         ✅
Seuil >= 5                     ✅
Recherche SPL                  ✅
Alerte déclenchée              ✅
```

---

## 5.6 Configuration de l’alerte

Nom utilisé :

```text
Detecting brute force attempts
```

Configuration consignée :

```text
Seuil          >= 5 échecs
Fenêtre        5 minutes
Sévérité       Medium
```

Le déclenchement a été confirmé.

---

## 5.7 MITRE ATT&CK

```text
TA0006    — Credential Access
T1110     — Brute Force
T1110.001 — Brute Force: Password Guessing
```

Le mapping `T1110.001` correspond au scénario de test du lab : plusieurs tentatives destinées à deviner des identifiants/mots de passe.

---

## 5.8 Faux positifs potentiels

**Aucun tuning réel n’a été nécessaire pendant le test contrôlé.**

En production, un volume d’échecs peut aussi provenir de :

- mot de passe expiré ou récemment changé ;
- service utilisant d’anciens identifiants ;
- tâche planifiée mal configurée ;
- lecteur réseau ou application utilisant des credentials périmés ;
- utilisateur répétant plusieurs fois une mauvaise saisie.

Ces cas doivent être mesurés avant d’introduire une exception.

---

## 5.9 Limites connues

La règle :

- compte les échecs mais ne prouve pas qu’un acteur tente réellement une attaque ;
- dépend de la qualité des champs `src`, `user` et `dest` ;
- ne différencie pas automatiquement brute force, service mal configuré et erreur utilisateur ;
- ne cherche pas une réussite après plusieurs échecs ;
- utilise un seuil fixe de cinq événements ;
- n’adapte pas le seuil au type de compte ou à la criticité de la destination.

### Conséquence

Le résultat signifie :

> « Un même groupe user/src/dest a produit au moins cinq échecs sur la période considérée »

et nécessite une qualification.

---

## 5.10 Tuning futur

À envisager après observation d’un environnement réel :

- séparer comptes utilisateurs / comptes techniques ;
- étudier les sources produisant régulièrement des échecs ;
- adapter le seuil et la fenêtre ;
- corréler avec une réussite ultérieure ;
- distinguer une source ciblant un seul compte d’une source ciblant de nombreux comptes ;
- introduire une whitelist uniquement pour des comportements légitimes démontrés.

---

## 5.11 Non-régression minimale

Après modification :

### Positif

Un jeu contrôlé d’au moins cinq échecs correspondant au même groupement doit apparaître.

### Négatif

Un nombre inférieur au seuil ne doit pas déclencher cette logique.

---

# 6. DET-003 — Explorer spawning command interpreter

## 6.1 Objectif

Détecter le lancement direct de `cmd.exe` ou `powershell.exe` par `explorer.exe`.

Cette relation parent/enfant peut être intéressante lorsqu’un utilisateur ouvre un fichier, un raccourci ou un script qui provoque ensuite l’exécution d’un interpréteur de commandes.

Cette détection est volontairement comportementale et large.

---

## 6.2 Télémétrie nécessaire

### Source

Process creation Windows / Sysmon normalisé dans :

```text
Endpoint.Processes
```

### Champs nécessaires

```text
dest
user
parent_process_name
process_name
process
```

---

## 6.3 Recherche SPL utilisée dans le lab

```spl
| tstats count min(_time) AS firstTime max(_time) AS lastTime
  from datamodel=Endpoint.Processes
  where Processes.parent_process_name="explorer.exe"
        (Processes.process_name="cmd.exe" OR Processes.process_name="powershell.exe")
  by Processes.dest Processes.user Processes.parent_process_name Processes.process_name Processes.process
| rename "Processes.*" AS *
| convert ctime(firstTime) ctime(lastTime)
| table firstTime lastTime dest user parent_process_name process_name process count
| sort - lastTime
```

---

## 6.4 Logique de détection

La règle cherche la relation :

```text
explorer.exe
    |
    +--> cmd.exe
    |
    +--> powershell.exe
```

Elle conserve ensuite :

- date ;
- machine ;
- utilisateur ;
- parent ;
- enfant ;
- ligne de commande ;
- nombre d’occurrences.

---

## 6.5 Test positif réalisé

Un fichier `.bat` a été lancé depuis Explorer.

Le scénario a produit un interpréteur de commandes enfant d’`explorer.exe`.

### Résultat

```text
Process creation générée  ✅
Relation parent/enfant    ✅
Mapping CIM               ✅
Recherche SPL             ✅
Déclenchement confirmé    ✅
```

---

## 6.6 Test négatif réalisé

Relation contrôlée :

```text
explorer.exe → notepad.exe
```

### Résultat

Ce cas ne correspond pas à la condition `cmd.exe OR powershell.exe` et sert de contrôle négatif.

---

## 6.7 Configuration de l’alerte

Libellé utilisé dans le lab :

```text
Explorer spawning command interpreter
```

Le déclenchement a été confirmé.

**La sévérité et la cadence exactes ne sont pas consignées dans l’archive de reprise ; elles ne sont donc pas inventées dans ce document.**

---

## 6.8 MITRE ATT&CK

Mapping direct selon l’interpréteur observé :

```text
T1059.003 — Command and Scripting Interpreter: Windows Command Shell
T1059.001 — Command and Scripting Interpreter: PowerShell
```

Mapping contextuel possible :

```text
T1204.002 — User Execution: Malicious File
```

### Important

`T1204.002` ne doit être retenu que si le contexte établit qu’un fichier ouvert par l’utilisateur est réellement malveillant ou fait partie du scénario d’attaque.

Le simple fait qu’un `.bat` soit lancé depuis Explorer **ne démontre pas** à lui seul `Malicious File`.

---

## 6.9 Faux positifs potentiels

Cette règle présente naturellement un risque de faux positifs plus important que DET-001.

Exemples légitimes possibles :

- utilisateur double-cliquant sur un fichier `.bat` ;
- raccourci d’administration ;
- script interne ;
- outil de support ;
- lancement volontaire d’une console via une action utilisateur.

Ces exemples sont des **cas possibles à qualifier**, et non des faux positifs observés et mesurés dans le lab.

---

## 6.10 Limites connues

La relation :

```text
explorer.exe → cmd.exe / powershell.exe
```

n’est pas malveillante en soi.

La règle :

- ne connaît pas la provenance du fichier lancé ;
- ne sait pas si l’utilisateur a volontairement lancé l’interpréteur ;
- ne corrèle pas avec téléchargement ou pièce jointe ;
- ne vérifie pas la signature d’un fichier ;
- ne tient pas compte de la réputation de la ligne de commande ;
- ne couvre que deux interpréteurs.

### Conséquence

Cette détection doit servir de :

> signal comportemental à enrichir

plutôt que de verdict autonome.

---

## 6.11 Tuning futur

Approches possibles, à valider avec des données réelles :

- lignes de commande inhabituelles ;
- exécution depuis `Downloads`, `Temp` ou profils utilisateur ;
- extensions de fichiers déclencheuses ;
- parent/grand-parent inhabituel ;
- PowerShell encodé ;
- processus enfant supplémentaire ;
- connexion réseau après l’exécution ;
- fréquence par utilisateur ;
- whitelist de scripts internes démontrés comme légitimes.

Aucun de ces filtres n’a été ajouté artificiellement dans le lab.

---

## 6.12 Non-régression minimale

### Positif

```text
Explorer → fichier de test → cmd.exe ou powershell.exe
```

doit rester visible.

### Négatif

```text
Explorer → notepad.exe
```

doit rester hors de la détection.

---

# 7. Matrice MITRE ATT&CK

| Règle | Technique | Utilisation dans le document |
|---|---|---|
| DET-001 | T1059.001 — PowerShell | Direct |
| DET-001 | T1027.010 — Command Obfuscation | Direct |
| DET-002 | T1110 — Brute Force | Direct |
| DET-002 | T1110.001 — Password Guessing | Direct selon scénario du lab |
| DET-003 | T1059.003 — Windows Command Shell | Direct si enfant `cmd.exe` |
| DET-003 | T1059.001 — PowerShell | Direct si enfant `powershell.exe` |
| DET-003 | T1204.002 — Malicious File | Conditionnel, nécessite contexte supplémentaire |

---

# 8. Comparatif qualité des trois règles

## DET-001

```text
Signal          relativement précis
Contexte        ligne de commande PowerShell
Test positif    oui
Test négatif    oui
Tuning réel     non nécessaire dans le lab
Risque FP       à mesurer en production
```

## DET-002

```text
Signal          agrégation d’échecs
Contexte        user / src / dest
Test positif    oui
Seuil           5
Tuning réel     non réalisé
Risque FP       dépend fortement des comptes/services
```

## DET-003

```text
Signal          comportement parent/enfant
Contexte        explorer → shell
Test positif    oui
Test négatif    oui
Tuning réel     non réalisé
Risque FP       plus élevé par conception
```

---

# 9. Principe de tuning retenu

Le lab a volontairement évité une mauvaise pratique :

> créer artificiellement des exclusions sans avoir observé de faux positifs.

La démarche retenue est :

```text
1. déployer la logique initiale
2. produire un test positif
3. produire un test négatif
4. observer les déclenchements
5. identifier un faux positif réel
6. comprendre sa cause
7. choisir le filtre le moins destructeur
8. retester positif + négatif
9. documenter la modification
```

Une whitelist doit donc avoir :

```text
une raison
+ une preuve
+ un périmètre
+ une validation
```

---

# 10. Modèle de fiche pour une future détection

```text
ID :
Nom :
Statut :
Auteur :
Date :

Objectif :
Comportement recherché :

Source(s) :
Index :
Data Model :
Champs obligatoires :

SPL :

Fenêtre :
Cadence :
Seuil :
Sévérité :

Test positif :
Résultat :

Test négatif :
Résultat :

MITRE ATT&CK :

Faux positifs observés :
Faux positifs potentiels :

Tuning appliqué :
Justification :

Limites :

Procédure d’investigation :

Test de non-régression :

Historique des versions :
```

---

# 11. État réel à la fin du lab de détection

Ce qui a réellement été réalisé :

```text
DET-001  conçue      ✅
         SPL         ✅
         test +      ✅
         test -      ✅
         alerte      ✅
         déclenchée  ✅
         MITRE       ✅

DET-002  conçue      ✅
         SPL         ✅
         test +      ✅
         seuil       ✅
         alerte      ✅
         déclenchée  ✅
         MITRE       ✅

DET-003  conçue      ✅
         SPL         ✅
         test +      ✅
         test -      ✅
         déclenchée  ✅
         MITRE       ✅
```

Ce qui n’est **pas** revendiqué :

```text
tuning sur trafic de production        ❌
whitelists validées en production      ❌
mesure long terme du taux de FP        ❌
déploiement multi-indexers             ❌
validation à grande échelle            ❌
```

Cette distinction est volontaire : le livrable doit démontrer la méthode sans transformer un home lab en expérience de production fictive.

---

# 12. Conclusion

Les trois règles illustrent trois logiques complémentaires :

```text
DET-001
pattern sur ligne de commande
        ↓
PowerShell encodé

DET-002
agrégation / seuil
        ↓
échecs d’authentification répétés

DET-003
relation processus parent/enfant
        ↓
Explorer → interpréteur de commandes
```

Le résultat utile du lab n’est donc pas seulement « trois alertes ».

Il démontre une chaîne complète :

```text
télémétrie Windows
→ parsing
→ normalisation CIM
→ tstats
→ logique de détection
→ test positif
→ test négatif
→ mapping MITRE
→ limites
→ préparation du tuning
```

C’est cette chaîne qui constitue le livrable Builder.

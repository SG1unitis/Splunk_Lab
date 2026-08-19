# 13.6 — Mémo / pense-bête / glossaire — Lab Splunk Builder

**Version :** 1.0  
**Date :** 17 août 2026  
**But :** comprendre le projet sans l’avoir construit, ou pouvoir y replonger après plusieurs mois / années  
**Périmètre :** tout ce qui a été réellement vu et utilisé dans le Lab Splunk Builder jusqu’à l’étape 13

---

# 0. Comment utiliser ce document

Ce mémo a deux usages.

## Usage A — Je découvre complètement le projet

Lire dans cet ordre :

1. **Le projet en 5 minutes**
2. **Architecture du lab**
3. **Le trajet d’un événement**
4. **Les 10 concepts indispensables**
5. **Glossaire thématique**
6. **Glossaire alphabétique**
7. **Commandes et recherches à connaître**

## Usage B — Je reviens dans 6 mois ou 3 ans

Commencer directement par :

1. **Checklist de reprise**
2. **Adresses / ports**
3. **État actuel du projet**
4. **Incidents et particularités déjà rencontrés**
5. Chercher ensuite le mot oublié dans le glossaire.

---

# 1. Le projet en 5 minutes

Le lab reproduit, à petite échelle, une chaîne de travail de type **Splunk Builder / Detection Engineering**.

Le principe :

```text
Windows produit des événements
        ↓
Splunk Universal Forwarder les collecte
        ↓
les événements sont envoyés à SPLUNK01
        ↓
Splunk les indexe
        ↓
des Add-ons extraient / normalisent les champs
        ↓
CIM fournit un modèle commun
        ↓
des recherches SPL détectent certains comportements
        ↓
les recherches deviennent des alertes planifiées
        ↓
la plateforme elle-même est supervisée
        ↓
la configuration des forwarders est centralisée
```

Le projet ne consiste donc pas seulement à « faire des recherches dans Splunk ».

Il couvre :

```text
infrastructure
collecte
forwarding
indexation
qualité des données
normalisation
détection
tests
alerting
API REST
automatisation Python
Deployment Server
gestion centralisée
supervision
troubleshooting
documentation
```

---

# 2. Architecture du lab

## 2.1 Machines

```text
                         VirtualBox
                             │
                             ▼
                       ┌──────────┐
                       │ pfSense  │
                       │10.0.0.1  │
                       └────┬─────┘
                            │ LAN 10.0.0.0/24
            ┌───────────────┼──────────────────┐
            │               │                  │
            ▼               ▼                  ▼
       ┌─────────┐     ┌──────────┐      ┌─────────────┐
       │  DC01   │     │ WinClient│      │  SPLUNK01   │
       │10.0.0.5 │     │10.0.0.10│      │10.0.0.20   │
       └────┬────┘     └──────────┘      └──────┬──────┘
            │                                    │
            │ Splunk UF                          │ Splunk Enterprise
            │ Sysmon                             │ Ubuntu 24.04
            │ Security                           │
            │ PowerShell                         │
            └──────── TCP/9997 ─────────────────►│
```

## 2.2 Rôles

### pfSense — `10.0.0.1`

Routeur / passerelle du réseau interne.

```text
WAN = NAT VirtualBox
LAN = 10.0.0.1/24
DHCP = désactivé
```

### DC01 — `10.0.0.5`

Windows Server.

Rôles :

```text
Active Directory
DNS
domaine corpo.local
Sysmon
Splunk Universal Forwarder
source principale de télémétrie
```

### Poste Windows — `10.0.0.10`

Client Windows membre de `corpo.local`.

### SPLUNK01 — `10.0.0.20`

Ubuntu Server 24.04 hébergeant :

```text
Splunk Enterprise 10.4.1
Splunk Web
REST API
receiver TCP
Deployment Server
Monitoring Console
index windows
détections / alertes
```

---

# 3. Les ports à retenir

```text
8000/TCP
→ Splunk Web

8089/TCP
→ port management Splunk
→ REST API
→ Deployment Server / Deployment Client

9997/TCP
→ réception des événements provenant du Universal Forwarder
```

Astuce mentale :

```text
8000 = humain / navigateur
8089 = administration / API / management
9997 = données des forwarders
```

---

# 4. Le trajet d’un événement

Prenons un événement Sysmon de création de processus.

```text
1. Windows crée un processus
           ↓
2. Sysmon produit un événement
           ↓
3. Windows Event Log le stocke
           ↓
4. Universal Forwarder lit le canal
           ↓
5. inputs.conf détermine QUOI collecter
           ↓
6. outputs.conf détermine OÙ envoyer
           ↓
7. UF ouvre / utilise la connexion TCP vers SPLUNK01:9997
           ↓
8. Splunk Enterprise reçoit l’événement
           ↓
9. l’événement entre dans index=windows
           ↓
10. Add-on Sysmon / connaissances Splunk extraient les champs
           ↓
11. CIM peut normaliser l’événement vers Endpoint.Processes
           ↓
12. tstats peut interroger ce Data Model
           ↓
13. une règle peut détecter le comportement
           ↓
14. une saved search planifiée peut générer une alerte
```

Si une détection ne fonctionne plus, il faut donc déterminer **à quel étage cette chaîne casse**.

---

# 5. Les 10 concepts indispensables

Si tu ne dois retenir que dix choses :

## 1. Universal Forwarder

Petit agent Splunk installé sur DC01.

Il collecte et transmet les événements.

## 2. `inputs.conf`

Définit principalement :

> **QUOI collecter ?**

## 3. `outputs.conf`

Définit principalement :

> **OÙ envoyer ?**

Dans le lab :

```text
10.0.0.20:9997
```

## 4. Index

Zone logique où Splunk stocke les événements.

Dans le lab :

```text
index=windows
```

## 5. Source / sourcetype

Ils décrivent l’origine et la manière dont Splunk doit interpréter les événements.

Avoir des événements sans bon sourcetype peut donner des données présentes mais mal exploitables.

## 6. `btool`

Outil fondamental pour savoir **quelle configuration Splunk applique réellement**.

## 7. CIM

Modèle commun permettant d’utiliser des noms de champs standardisés entre différentes sources.

## 8. Data Model

Structure logique utilisée notamment par `tstats`.

Dans le lab :

```text
Endpoint.Processes
Authentication.Authentication
```

## 9. `tstats`

Commande SPL très efficace pour interroger les Data Models / résumés.

## 10. `_internal`

Index contenant les événements internes de Splunk.

C’est l’une des premières sources à consulter quand Splunk lui-même a un problème.

---

# 6. État actuel du projet

```text
Étapes 1 à 11   ✅ terminées

12
Pannes volontaires / troubleshooting
                   ⏸ mise en pause volontairement

13
Livrables Builder
  13.1 stratégie supervision           ✅
  13.2 runbook                         ✅ V1
  13.3 documentation règles           ✅
  13.4 architecture + planning        ✅
  13.5 contrôle / assemblage          ✅
  13.6 mémo / glossaire               ✅ présent document

14
GitHub / portfolio                    ✅

15
Synthèse compétences ↔ fiche de poste ⏳ hors périmètre du dépôt
```

Important :

> Le runbook 13.2 est une V1 tant que l’étape 12 n’a pas été réellement rejouée.

---

# 7. Checklist de reprise après une longue interruption

Si tu rouvres ce lab après plusieurs mois ou années, suis cette séquence.

## Étape 1 — Retrouver l’architecture

```text
pfSense   10.0.0.1
DC01      10.0.0.5
WinClient 10.0.0.10
SPLUNK01  10.0.0.20
```

## Étape 2 — Vérifier SPLUNK01

```bash
sudo -u splunk /opt/splunk/bin/splunk status
systemctl status Splunkd --no-pager
df -h /
free -h
```

## Étape 3 — Vérifier le receiver

Le forwarder doit envoyer vers :

```text
10.0.0.20:9997
```

## Étape 4 — Vérifier DC01

```powershell
Get-Service SplunkForwarder
Test-NetConnection 10.0.0.20 -Port 9997
Test-NetConnection 10.0.0.20 -Port 8089
```

## Étape 5 — Vérifier qu’il existe des événements récents

```spl
index=windows earliest=-15m
| stats count by source
```

## Étape 6 — Vérifier les trois sources principales

```text
Security
Microsoft-Windows-Sysmon/Operational
Microsoft-Windows-PowerShell/Operational
```

## Étape 7 — Vérifier les Data Models

```spl
| tstats count
  from datamodel=Endpoint.Processes
  by Processes.dest Processes.user Processes.process_name
```

et vérifier également `Authentication.Authentication`.

## Étape 8 — Vérifier la supervision

Ouvrir :

```text
Monitoring Console
Forwarder Monitoring
Builder - Splunk Platform Health
```

## Étape 9 — Vérifier les configurations effectives

Avec `btool --debug`.

## Étape 10 — Lire les documents

Ordre conseillé :

```text
13.4 Architecture
13.1 Supervision
13.3 Détections
13.2 Runbook
13.6 Mémo
```

---

# 8. Glossaire — Architecture et réseau

## Active Directory — AD

Service d’annuaire Microsoft.

Dans le lab, DC01 fournit Active Directory pour le domaine :

```text
corpo.local
```

AD gère notamment les identités, ordinateurs et relations de domaine.

---

## DNS

Domain Name System.

Permet de traduire des noms en adresses IP.

DC01 assure également le rôle DNS du domaine.

---

## DHCP

Dynamic Host Configuration Protocol.

Distribue automatiquement des paramètres réseau.

Dans ce lab, le DHCP de pfSense est **désactivé** et les adresses sont fixées manuellement.

---

## LAN

Local Area Network.

Réseau local du lab :

```text
10.0.0.0/24
```

---

## NAT

Network Address Translation.

Le WAN de pfSense utilise le NAT de VirtualBox pour permettre au lab de sortir vers l’extérieur sans exposer directement chaque VM.

---

## pfSense

Pare-feu / routeur utilisé comme passerelle du lab.

Adresse LAN :

```text
10.0.0.1
```

---

## TCP

Transmission Control Protocol.

Protocole de transport utilisé notamment par :

```text
8089
9997
```

---

## Port

Numéro logique permettant de distinguer plusieurs services réseau sur une même machine.

Exemple :

```text
10.0.0.20:9997
```

signifie :

```text
machine = 10.0.0.20
service = port TCP 9997
```

---

## VirtualBox

Hyperviseur utilisé pour exécuter les VM du lab.

---

# 9. Glossaire — Composants Splunk

## Splunk Enterprise

Produit Splunk complet installé sur SPLUNK01.

Dans ce lab, une seule instance remplit plusieurs rôles :

```text
réception
indexation
recherche
Web
API
Deployment Server
Monitoring Console
alerting
```

Dans une grosse architecture, ces rôles peuvent être séparés.

---

## SPLUNK01

Nom donné à la VM Ubuntu qui héberge Splunk Enterprise.

```text
IP : 10.0.0.20
Splunk : 10.4.1
```

---

## Splunk Web

Interface graphique accessible via navigateur.

Dans le lab :

```text
http(s)://10.0.0.20:8000
```

Elle sert notamment à :

```text
rechercher
configurer
créer des alertes
ouvrir Monitoring Console
administrer Deployment Server
```

---

## `splunkd`

Processus / daemon principal de Splunk.

C’est le cœur du moteur Splunk.

Commande de contrôle :

```bash
sudo -u splunk /opt/splunk/bin/splunk status
```

---

## Splunkd / service systemd

Attention à la distinction :

```text
splunkd
= processus Splunk

Splunkd.service / service systemd
= manière dont Linux gère le démarrage du produit
```

Un diagnostic peut vérifier les deux.

---

## Universal Forwarder — UF

Agent Splunk léger destiné à collecter et transmettre des données.

Dans le lab il est installé sur :

```text
DC01
```

Il n’est pas le serveur qui stocke les événements.

Il les **forwarde** vers SPLUNK01.

---

## Forwarder

Terme générique pour un composant Splunk qui transmet des données à une autre instance Splunk.

Le lab utilise un :

```text
Universal Forwarder
```

---

## Receiver

Instance Splunk configurée pour accepter les données des forwarders.

Dans le lab :

```text
SPLUNK01 écoute sur 9997/TCP
```

---

## Indexer

Composant qui reçoit, traite et stocke les événements dans des indexes.

Dans ce lab standalone, SPLUNK01 joue également ce rôle.

---

## Search Head

Rôle Splunk depuis lequel les utilisateurs lancent les recherches.

Dans ce lab standalone, SPLUNK01 remplit aussi cette fonction.

Il n’existe pas de Search Head séparé.

---

## Standalone

Architecture dans laquelle une seule instance Splunk remplit plusieurs fonctions.

C’est le cas du lab.

À ne pas confondre avec une architecture distribuée de production.

---

# 10. Glossaire — Données Splunk

## Event / événement

Unité de donnée indexée par Splunk.

Un événement peut par exemple représenter :

```text
une connexion Windows
une création de processus Sysmon
un bloc PowerShell
un log interne Splunk
```

---

## Index

Espace logique dans lequel Splunk stocke les événements.

Index principal du projet :

```text
windows
```

---

## `index=windows`

Filtre SPL indiquant :

> chercher uniquement dans l’index `windows`.

---

## `_internal`

Index interne Splunk.

Contient notamment :

```text
splunkd.log
metrics.log
scheduler.log
```

Très important pour le troubleshooting.

---

## `_introspection`

Index / données d’introspection Splunk utilisés pour observer les ressources et le comportement interne de la plateforme.

---

## Host

Machine à laquelle Splunk associe un événement.

Exemple :

```text
DC01
```

---

## Source

Origine logique / technique de l’événement.

Elle aide à savoir d’où vient la donnée.

Exemples dans le lab :

```text
Security
Microsoft-Windows-Sysmon/Operational
Microsoft-Windows-PowerShell/Operational
```

---

## Sourcetype

Façon dont Splunk classe et interprète un format de données.

Le sourcetype détermine de nombreuses connaissances Splunk et extractions de champs.

Dans le lab, un point important a été :

```text
XmlWinEventLog
```

Des sourcetypes forcés trop spécifiques avaient empêché certaines extractions propres.

---

## `XmlWinEventLog`

Sourcetype utilisé pour les Windows Event Logs rendus en XML.

Il a permis aux Add-ons Splunk appropriés de mieux extraire les champs.

---

## Champ / field

Information extraite d’un événement et exploitable dans SPL.

Exemples :

```text
EventCode
User
Image
CommandLine
ProcessId
src
dest
action
```

---

## `_time`

Horodatage logique de l’événement.

Il représente quand l’événement est considéré comme s’étant produit.

---

## `_indextime`

Moment où Splunk a indexé l’événement.

La différence :

```text
_indextime - _time
```

permet d’estimer le délai d’indexation.

---

## Bucket

Unité de stockage interne utilisée par les indexes Splunk.

Le Monitoring Console montrait notamment le nombre de buckets de la plateforme.

Pour le lab, il suffit surtout de retenir :

> les événements d’un index sont physiquement organisés dans des buckets.

---

# 11. Glossaire — Fichiers de configuration Splunk

## Fichier `.conf`

Splunk stocke une grande partie de sa configuration dans des fichiers texte `.conf`.

Exemples utilisés :

```text
inputs.conf
outputs.conf
deploymentclient.conf
serverclass.conf
indexes.conf
```

---

## `inputs.conf`

Décrit les entrées de données.

Question mentale :

> **QUOI collecter ?**

Dans `TA_builder_windows`, il contient la collecte :

```text
Security
Sysmon
PowerShell
```

---

## `outputs.conf`

Décrit les destinations de forwarding.

Question mentale :

> **OÙ envoyer ?**

Destination du lab :

```text
10.0.0.20:9997
```

---

## `deploymentclient.conf`

Configuration d’un agent qui doit contacter un Deployment Server.

Sur DC01 :

```ini
[deployment-client]
clientName = DC01

[target-broker:deploymentServer]
targetUri = 10.0.0.20:8089
```

Question mentale :

> **Quel Deployment Server dois-je contacter ?**

---

## `serverclass.conf`

Configuration logique côté Deployment Server utilisée pour cibler des groupes de clients.

Question mentale :

> **À quels agents dois-je distribuer telle configuration ?**

Dans le lab, la Server Class :

```text
SC_Windows_DC
```

cible DC01.

---

## `indexes.conf`

Fichier définissant les indexes Splunk.

L’index `windows` a été créé avec ses chemins de stockage et une limite de taille.

---

## `$SPLUNK_HOME`

Variable conceptuelle / environnement désignant le répertoire d’installation de Splunk.

Sur SPLUNK01 :

```text
/opt/splunk
```

Sur DC01, le chemin du Universal Forwarder doit être vérifié localement avant d’utiliser une variable dans PowerShell.

---

## `$SPLUNK_DB`

Variable Splunk désignant l’emplacement de stockage des indexes.

Elle est utilisée dans `indexes.conf`.

---

# 12. Glossaire — Précédence et `btool`

## Précédence de configuration

Plusieurs fichiers peuvent définir la même option.

Splunk doit décider laquelle gagne.

Ordre retenu dans le cas étudié :

```text
system/local
    ↓
apps/*/local
    ↓
apps/*/default
    ↓
system/default
```

Le niveau le plus prioritaire gagne.

---

## `default/`

Répertoire généralement utilisé pour les paramètres fournis par défaut avec une app.

Bonne pratique conceptuelle :

> ne pas modifier les fichiers `default` d’une app tierce lorsqu’une surcharge `local` peut être utilisée.

---

## `local/`

Répertoire utilisé pour les surcharges / configurations locales.

Les valeurs de `local` prennent généralement le dessus sur celles de `default` dans le même contexte d’app.

---

## `system/local`

Zone de configuration locale globale Splunk.

Dans le lab, un ancien :

```text
etc/system/local/outputs.conf
```

prenait la priorité sur l’app distribuée.

---

## `apps/*/local`

Configuration locale d’une application Splunk.

Après migration, la destination effective provenait de :

```text
etc/apps/TA_builder_outputs/local/outputs.conf
```

---

## `btool`

Outil CLI Splunk qui reconstruit la configuration effective après prise en compte de la précédence.

Exemple :

```powershell
splunk.exe btool outputs list --debug
```

---

## `btool --debug`

La variante `--debug` affiche aussi **le fichier d’origine de chaque valeur**.

C’est essentiel pour répondre à :

> Pourquoi Splunk n’applique-t-il pas le fichier que je viens de modifier ?

---

## Configuration effective

Configuration réellement appliquée après fusion de toutes les couches.

Elle peut être différente du contenu du fichier que tu regardes.

C’est pourquoi :

```text
fichier correct
≠
configuration effective correcte
```

---

# 13. Glossaire — Deployment Server

## Deployment Server — DS

Fonction Splunk permettant de distribuer des apps / configurations à des clients Splunk.

Dans le lab :

```text
SPLUNK01 = Deployment Server
DC01 = Deployment Client
```

---

## Deployment Client

Instance Splunk qui contacte un Deployment Server pour récupérer sa configuration.

DC01 remplit ce rôle.

---

## Agent Management

Interface Splunk Web utilisée pour gérer les Deployment Clients, Server Classes et apps distribuées.

---

## Server Class

Groupe logique définissant :

```text
quels clients sont ciblés
+
quelles apps leur sont distribuées
```

Dans le lab :

```text
SC_Windows_DC
```

---

## Deployment App

Application placée côté Deployment Server et distribuée aux clients.

---

## `TA_ds_test`

Première app de test utilisée pour valider la distribution via Deployment Server.

Elle contenait notamment un fichier témoin.

Elle a ensuite été retirée proprement.

---

## `TA_builder_windows`

App gérée centralement contenant les inputs Windows.

Question mentale :

> **QUOI collecter ?**

---

## `TA_builder_outputs`

App gérée centralement contenant le forwarding.

Question mentale :

> **OÙ envoyer ?**

---

## Reload Deployment Server

Action demandant au Deployment Server de relire sa configuration et ses apps.

Le cycle de mise à jour a utilisé :

```text
modification
→ reload
→ propagation
→ validation
```

---

## SHA-256

Fonction de hachage utilisée pour vérifier qu’un fichier distribué sur DC01 correspondait bien au fichier présent côté serveur.

Ici, elle sert de preuve d’intégrité / identité du fichier déployé.

---

# 14. Glossaire — Windows Event Logs

## Windows Event Log

Système de journaux natif Windows.

Les canaux utilisés dans le lab fournissent la télémétrie à Splunk.

---

## Security

Journal Windows contenant notamment les événements liés à l’authentification et à la sécurité.

Il alimente notamment :

```text
Authentication.Authentication
```

---

## Sysmon

System Monitor de Microsoft Sysinternals.

Il enrichit fortement la télémétrie Windows.

Dans le lab, Sysmon est surtout utilisé pour les créations de processus.

---

## Sysmon EventCode 1

Événement Sysmon de création de processus.

Il expose notamment :

```text
Image
CommandLine
ParentImage
ProcessId
User
```

Il est fondamental pour les règles DET-001 et DET-003.

---

## PowerShell Operational

Canal Windows :

```text
Microsoft-Windows-PowerShell/Operational
```

Collecté par le UF.

---

## Script Block Logging

Fonction PowerShell enregistrant le contenu des blocs de script.

Événement important :

```text
EventCode 4104
```

Champ observé :

```text
ScriptBlockText
```

---

## Module Logging

Journalisation PowerShell de l’activité des modules.

Événement important :

```text
EventCode 4103
```

---

## `renderXml = true`

Option de collecte Windows demandant à Splunk de récupérer l’événement sous forme XML.

C’est important pour l’exploitation des champs via les Add-ons.

---

## `current_only`

Option des inputs Windows.

Dans le lab :

```text
current_only = 0
```

permettait de ne pas se limiter uniquement aux événements créés après démarrage de la collecte.

---

## `start_from = oldest`

Demande de commencer par les plus anciens événements disponibles lors du démarrage de la collecte concernée.

---

## `evt_resolve_ad_obj`

Option de collecte Windows relative à la résolution d’objets Active Directory.

Dans la collecte Security du lab :

```text
evt_resolve_ad_obj = 0
```

---

# 15. Glossaire — Splunk Add-ons et TA

## App Splunk

Ensemble structuré pouvant contenir :

```text
configurations
connaissances
dashboards
recherches
scripts
```

---

## Add-on

App principalement destinée à apporter des capacités techniques :

```text
collecte
parsing
extractions
normalisation
connaissances
```

---

## TA — Technology Add-on

Convention courante de nommage pour un add-on technique Splunk.

Exemples :

```text
TA_builder_windows
TA_builder_outputs
```

---

## Splunk Add-on for Microsoft Windows

Add-on officiel utilisé dans le lab pour obtenir une intégration propre des Windows Event Logs, notamment Security.

Version utilisée dans le lab :

```text
10.0.1
```

---

## Splunk Add-on for Microsoft Sysmon

Add-on utilisé pour améliorer l’interprétation des événements Sysmon.

Version utilisée :

```text
5.0.1
```

---

## `.spl`

Extension couramment utilisée pour les packages d’applications Splunk distribuables.

Dans le lab, le package Sysmon a dû être extrait manuellement côté UF en raison d’un problème d’authentification CLI locale.

---

# 16. Glossaire — CIM et Data Models

## CIM

Common Information Model.

Ensemble de conventions Splunk permettant à différentes sources d’utiliser un vocabulaire commun.

Exemple :

Un événement d’authentification Windows et un événement d’authentification d’un autre produit peuvent être normalisés vers des champs comme :

```text
user
src
dest
action
```

---

## Splunk Common Information Model Add-on

Add-on installant les définitions et connaissances CIM nécessaires.

---

## Normalisation

Transformation logique permettant d’exprimer des événements différents avec des champs et catégories communes.

---

## Data Model

Modèle structuré regroupant des données selon un schéma logique.

Dans le lab :

```text
Endpoint.Processes
Authentication.Authentication
```

---

## Endpoint

Data Model CIM décrivant des activités liées aux terminaux.

Le lab utilise notamment :

```text
Endpoint.Processes
```

---

## `Endpoint.Processes`

Jeu de données représentant les processus.

Champs utilisés :

```text
process
process_name
process_id
parent_process
parent_process_name
dest
user
```

---

## Authentication

Data Model CIM des événements d’authentification.

Le lab utilise :

```text
Authentication.Authentication
```

---

## `Authentication.Authentication`

Jeu de données contenant notamment :

```text
user
src
dest
action
```

---

## `tag=authentication`

Tag CIM aidant Splunk à reconnaître des événements comme appartenant au domaine Authentication.

---

## Accélération de Data Model

Mécanisme Splunk pré-calculant / résumant des données pour accélérer certaines recherches.

Les Data Models :

```text
Endpoint
Authentication
```

ont été accélérés dans le lab.

---

## Summary / résumé

Données pré-calculées utilisées par l’accélération.

Elles peuvent avoir un léger retard par rapport aux événements les plus récents.

---

## `summariesonly=true`

Option indiquant à `tstats` de n’utiliser que les résumés accélérés.

Leçon du lab :

> une recherche limitée aux summaries peut ne pas voir immédiatement les événements les plus récents.

---

# 17. Glossaire — SPL

## SPL

Search Processing Language.

Langage de recherche de Splunk.

Exemple minimal :

```spl
index=windows
```

---

## Pipeline SPL

Les commandes sont généralement chaînées avec :

```text
|
```

Exemple :

```spl
index=windows
| stats count by source
| sort - count
```

---

## `stats`

Commande SPL qui calcule des agrégations sur les événements retournés par une recherche.

Exemple :

```spl
| stats count by source
```

---

## `tstats`

Commande optimisée utilisant notamment les Data Models et leurs métadonnées / summaries.

Exemple :

```spl
| tstats count
  from datamodel=Endpoint.Processes
  by Processes.process_name
```

---

## `count`

Nombre d’événements / lignes correspondant au groupement.

---

## `min()`

Fonction d’agrégation renvoyant la plus petite valeur.

Utilisée pour obtenir le premier `_time`.

---

## `max()`

Fonction d’agrégation renvoyant la plus grande valeur.

---

## `avg()`

Moyenne.

Dans le lab :

```text
avg(delay_sec)
```

---

## `perc95()`

95e percentile.

Dans le lab, il sert à mesurer une latence représentative des cas élevés sans se limiter au maximum absolu.

---

## `eval`

Commande permettant de calculer ou transformer des champs.

Exemple :

```spl
| eval delay_sec=_indextime-_time
```

---

## `round()`

Fonction d’arrondi.

Erreur rencontrée dans le lab :

```text
Unknown search command 'round'
```

Pourquoi ?

Parce que `round` **n’est pas une commande SPL autonome**.

Correct :

```spl
| eval avg_delay=round(avg_delay,2)
```

Incorrect :

```spl
| round ...
```

---

## `where`

Filtre basé sur une expression.

Exemple :

```spl
| where count >= 5
```

---

## `match()`

Fonction utilisant une expression régulière pour tester une chaîne.

Utilisée dans DET-001 pour reconnaître les variantes de `EncodedCommand`.

---

## Regex / expression régulière

Syntaxe permettant de décrire un motif textuel.

Exemple simplifié :

```text
EncodedCommand + chaîne Base64
```

---

## `rename`

Renomme les champs.

Dans les recherches CIM :

```spl
| rename "Processes.*" AS *
```

supprime le préfixe logique `Processes.` des champs retournés.

---

## `table`

Affiche uniquement les champs choisis.

---

## `sort`

Trie les résultats.

Exemple :

```spl
| sort - count
```

Le `-` signifie tri décroissant.

---

## `dedup`

Garde généralement une seule occurrence par valeur d’un champ.

Utilisé pour obtenir une vue compacte des forwarders connectés.

---

## `convert ctime()`

Convertit un timestamp epoch vers une date lisible.

---

## `latest()`

Fonction permettant d’obtenir la valeur associée au dernier événement dans certains contextes.

---

## `earliest`

Début de la fenêtre temporelle de recherche.

Exemple :

```text
earliest=-60m
```

= chercher depuis 60 minutes.

---

## `latest` — borne temporelle

Fin de fenêtre de recherche.

Attention :

`latest` peut désigner selon le contexte une borne de temps ou une fonction d’agrégation `latest()`.

---

## `by`

Définit les champs de regroupement dans `stats` / `tstats`.

---

# 18. Glossaire — Detection Engineering

## Detection Engineering

Discipline consistant à concevoir, tester, déployer, maintenir et améliorer des mécanismes de détection.

Ce lab traite la chaîne :

```text
donnée
→ normalisation
→ règle
→ test
→ alerte
→ tuning
→ supervision
→ documentation
```

---

## Règle de détection

Logique permettant d’identifier un comportement intéressant ou suspect dans les événements.

Trois règles du lab :

```text
DET-001 PowerShell Encoded Command
DET-002 Brute force Authentication
DET-003 Explorer spawning command interpreter
```

---

## DET-001

Détecte :

```text
powershell.exe
+
argument EncodedCommand
+
chaîne ressemblant à du Base64
```

---

## DET-002

Détecte au moins :

```text
5 échecs d’authentification
```

regroupés par :

```text
user
src
dest
```

sur la fenêtre de recherche.

---

## DET-003

Détecte :

```text
explorer.exe
    ↓
cmd.exe ou powershell.exe
```

C’est un signal comportemental, pas une preuve automatique de malveillance.

---

## Test positif

Test créé volontairement pour **faire déclencher** une règle.

But :

> vérifier que la logique voit bien ce qu’elle est censée voir.

---

## Test négatif

Test créé volontairement pour **ne pas déclencher** la règle.

But :

> vérifier que la règle n’est pas tellement large qu’elle détecte n’importe quoi.

---

## Baseline

Référence initiale permettant de comparer les comportements futurs.

Les tests positifs / négatifs du lab fournissent une baseline minimale.

---

## Faux positif — FP

Déclenchement techniquement conforme à la règle mais correspondant à une activité légitime.

Important :

> un événement qui « semble légitime » n’est pas encore un faux positif démontré.

---

## Tuning / fine tuning

Ajustement d’une règle pour améliorer sa précision ou son coût.

Peut agir sur :

```text
seuil
fenêtre
filtre
champ
périmètre
whitelist
logique
```

---

## Whitelist / liste blanche

Exclusion documentée d’un comportement légitime.

Règle retenue dans le lab :

```text
pas de whitelist artificielle
sans faux positif réel observé
```

---

## Non-régression

Vérification qu’une modification ne casse pas un comportement qui fonctionnait auparavant.

Pour une règle :

```text
test positif doit continuer à matcher
+
test négatif doit continuer à ne pas matcher
```

---

## Saved Search

Recherche sauvegardée dans Splunk.

Elle peut être :

```text
manuelle
planifiée
utilisée comme alerte
```

---

## Scheduled Search

Saved Search exécutée automatiquement selon un calendrier.

---

## Alert / alerte

Mécanisme déclenché quand une recherche planifiée retourne une condition définie.

---

## Trigger once

Mode dans lequel Splunk crée un déclenchement unique pour une exécution donnée plutôt que plusieurs actions par résultat.

---

## Severity

Niveau de sévérité d’une alerte.

Exemples utilisés :

```text
Medium
High
```

---

# 19. Glossaire — MITRE ATT&CK

## MITRE ATT&CK

Base de connaissances décrivant des comportements et techniques adverses.

Elle permet de rattacher une détection à un comportement connu.

---

## Tactic / tactique

Objectif général poursuivi par l’attaquant.

Exemple :

```text
TA0006 Credential Access
```

---

## Technique

Façon dont un attaquant réalise un objectif.

Exemple :

```text
T1110 Brute Force
```

---

## Sub-technique

Déclinaison plus précise d’une technique.

Exemple :

```text
T1110.001 Password Guessing
```

---

## T1059.001 — PowerShell

Sous-technique liée à l’utilisation de PowerShell comme interpréteur de commandes / scripts.

Utilisée pour :

```text
DET-001
DET-003 si powershell.exe
```

---

## T1027.010 — Command Obfuscation

Sous-technique liée à l’obfuscation de commandes.

Mapping principal pour la partie encodage / masquage de DET-001.

---

## T1110 / T1110.001 — Brute Force / Password Guessing

Mapping de DET-002.

---

## T1059.003 — Windows Command Shell

Mapping de DET-003 lorsque l’enfant est :

```text
cmd.exe
```

---

## T1204.002 — Malicious File

Mapping **conditionnel**.

Il ne faut pas l’affirmer uniquement parce qu’un fichier `.bat` a été lancé depuis Explorer.

Il faut un contexte montrant réellement une exécution de fichier malveillant.

---

# 20. Glossaire — API REST

## API

Application Programming Interface.

Permet à un programme de communiquer avec Splunk sans passer par l’interface graphique.

---

## REST API

API HTTP exposée par Splunk.

Dans le lab :

```text
https://SPLUNK01:8089
```

---

## Endpoint API

URL représentant une ressource ou une action API.

Exemples vus :

```text
/services/server/info
/services/search/jobs
/servicesNS/-/search/alerts/fired_alerts/-
```

---

## HTTP

Protocole utilisé pour les appels Web / API.

---

## HTTP 200

Code indiquant que la requête a réussi.

Premier test REST :

```text
HTTP 200
serverName = splunk01
version = 10.4.1
licenseState = OK
```

---

## HTTP 401

Code d’authentification / autorisation refusée.

Un endpoint trop spécifique de Fired Alerts avait retourné 401 avant correction du chemin utilisé.

---

## GET

Méthode HTTP principalement utilisée pour lire une ressource.

---

## POST

Méthode HTTP utilisée notamment pour créer un Search Job.

---

## `curl`

Outil CLI permettant d’effectuer des requêtes HTTP.

Exemple du lab :

```bash
curl ... "https://localhost:8089/services/server/info?output_mode=json"
```

---

## `-k` avec curl

Désactive la validation du certificat TLS.

Accepté uniquement dans ce lab contrôlé pour simplifier les tests.

À ne pas transposer automatiquement en production.

---

## JSON

Format de données utilisé pour échanger des structures avec l’API.

---

## `output_mode=json`

Paramètre demandant une réponse JSON à Splunk.

---

## Search Job

Recherche exécutée comme tâche côté Splunk.

Cycle :

```text
POST search/jobs
    ↓
SID
    ↓
polling
    ↓
isDone
    ↓
results
```

---

## SID

Search ID.

Identifiant unique d’un Search Job.

Métaphore :

```text
SID = numéro de ticket de la recherche
```

---

## Polling

Interroger régulièrement l’état d’une tâche pour savoir si elle est terminée.

Dans le lab :

> vérifier `isDone` avant de récupérer les résultats.

---

## `isDone`

Indicateur retourné par Splunk pour dire si un Search Job est terminé.

---

## Fired Alert

Instance d’une alerte qui s’est réellement déclenchée.

Différence :

```text
saved search / alert definition
= règle configurée

fired alert
= occurrence réellement déclenchée
```

---

## Cron

Syntaxe décrivant quand exécuter une recherche planifiée.

Exemple :

```text
*/5 * * * *
```

= toutes les cinq minutes.

---

# 21. Glossaire — Python utilisé avec Splunk

## Python

Langage utilisé dans l’étape API pour automatiser les interactions avec Splunk.

---

## `requests`

Bibliothèque Python HTTP utilisée pour appeler l’API REST.

---

## `getpass`

Module Python permettant de demander un mot de passe sans l’afficher directement dans le terminal.

---

## `verify=False`

Option de `requests` désactivant la validation du certificat TLS.

Utilisée uniquement dans le lab.

---

## Mini-SOAR

Petit outil d’automatisation inspiré des plateformes SOAR.

L’API Splunk a été étudiée notamment en vue d’automatiser :

```text
recherches
récupération d’alertes
enrichissement
actions externes
```

---

## SOAR

Security Orchestration, Automation and Response.

Plateforme ou logique qui automatise des tâches autour des alertes de sécurité.

---

# 22. Glossaire — Supervision Splunk

## Monitoring Console

Interface Splunk dédiée à la santé et aux performances de la plateforme.

Dans le lab, elle est configurée en mode :

```text
standalone
```

---

## Forwarder Monitoring

Vue permettant de suivre les forwarders connus et leur état / dernière communication.

DC01 y apparaît comme agent actif lorsque tout fonctionne.

---

## Platform Alert

Alerte fournie / configurée pour surveiller la plateforme Splunk elle-même.

Dans le lab :

```text
Missing forwarders
Saturated Event-Processing Queues
```

---

## `LAB - Windows ingestion stale`

Alerte personnalisée du lab.

But :

> prévenir si `index=windows` ne reçoit plus d’événement récent depuis plus de dix minutes.

---

## Stale

Donnée ou source devenue trop ancienne / silencieuse.

Ici :

```text
last event > seuil
→ ingestion stale
```

---

## Freshness / fraîcheur

Âge du dernier événement reçu.

Mesure centrale pour savoir si une source continue réellement à envoyer.

---

## Indexing latency / délai d’indexation

Temps approximatif entre :

```text
_time
et
_indextime
```

Formule :

```spl
| eval delay_sec=_indextime-_time
```

---

## Throughput / débit

Volume de données traité par unité de temps.

Dans Splunk, `metrics.log` expose notamment des mesures de throughput.

---

## `per_index_thruput`

Groupe de métriques lié au débit par index.

---

## Queue

File interne d’un pipeline Splunk.

Les événements traversent plusieurs étapes de traitement.

Une queue peut devenir un goulot d’étranglement.

---

## `blocked=true`

Indique dans certaines métriques qu’une queue est bloquée / saturée.

---

## `metrics.log`

Log interne Splunk contenant de nombreuses métriques de fonctionnement.

Utilisé pour :

```text
forwarder connections
throughput
queues
```

---

## `splunkd.log`

Log principal de Splunk.

Première source pour comprendre de nombreuses erreurs / warnings internes.

---

## `scheduler.log`

Log relatif au scheduler Splunk et aux recherches planifiées.

---

## Scheduler

Mécanisme qui décide quand exécuter les saved searches planifiées.

---

## Scheduler Activity

Vue Monitoring Console consacrée aux recherches planifiées.

---

## `status=skipped`

Recherche planifiée qui n’a pas été exécutée à l’instant prévu.

Dans le lab, de nombreux `skipped` ont été observés sur une VM limitée.

---

## Skip Ratio

Proportion de recherches planifiées qui ont été skipped.

Observation du lab :

```text
≈ 44,88 %
```

sur la période affichée.

---

## Search latency / scheduler latency

Retard entre le moment où une recherche aurait dû être exécutée et son exécution effective.

---

## `Builder - Splunk Platform Health`

Dashboard créé dans le lab.

Six panels :

```text
1. fraîcheur des sources Windows
2. forwarders connectés
3. erreurs Splunk
4. queues bloquées
5. débit de index=windows
6. délai d’indexation
```

---

## Splunkd Health Report

Fonction / vue de santé Splunk.

Particularité rencontrée :

l’icône Health renvoyait :

```text
The app "system" is not available
```

Le Health Report Manager restait accessible.

Décision du lab :

> ne pas bloquer le projet sur cette anomalie d’UI et utiliser Monitoring Console / autres contrôles.

---

# 23. Glossaire — Logs et messages rencontrés

## INFO

Niveau de log informatif.

Ne signifie généralement pas une anomalie.

---

## WARN

Avertissement.

Un WARN mérite d’être compris mais :

```text
WARN ≠ panne automatique
```

---

## ERROR

Erreur.

Nécessite généralement investigation lorsqu’elle correspond au symptôme.

---

## FATAL

Erreur critique pouvant empêcher le fonctionnement normal d’un composant.

---

## `TcpOutputProc`

Composant / logger Splunk lié à la sortie TCP des forwarders.

Très utile pour diagnostiquer :

```text
UF → receiver
```

---

## `DeploymentClient`

Logger / composant lié au fonctionnement du Deployment Client.

Peut être recherché dans `splunkd.log`.

---

## `LineBreakingProcessor`

Composant Splunk lié à la découpe des événements.

Un warning observé indiquait des lignes `audit.log` dépassant la limite de 10 000 octets et donc tronquées.

Ce warning a été considéré comme :

```text
problème potentiel de qualité de donnée interne
≠ panne générale de Splunk
```

---

## `TRUNCATE`

Paramètre Splunk contrôlant la taille maximale d’un événement avant troncature.

Dans les logs observés, la limite de 10 000 octets était atteinte.

---

# 24. Glossaire — Administration et CLI Linux

## CLI

Command Line Interface.

Administration via terminal plutôt que via interface graphique.

---

## `sudo -u splunk`

Exécute une commande en tant qu’utilisateur système `splunk`.

Exemple :

```bash
sudo -u splunk /opt/splunk/bin/splunk status
```

---

## `systemctl`

Commande Linux de gestion des services systemd.

Exemple :

```bash
systemctl status Splunkd --no-pager
```

---

## `df -h`

Affiche l’utilisation des systèmes de fichiers / disques dans un format lisible.

---

## `free -h`

Affiche l’utilisation de la RAM et de la swap.

---

## `uptime`

Affiche notamment la durée de fonctionnement et la charge du système.

---

## `ps aux --sort=-%mem`

Affiche les processus triés par consommation mémoire décroissante.

---

## `tail`

Affiche la fin d’un fichier.

Exemple :

```bash
tail -n 100 splunkd.log
```

---

## `tail -f`

Suit un fichier en temps réel à mesure que de nouvelles lignes apparaissent.

---

## `chown`

Modifie propriétaire / groupe d’un fichier ou dossier.

Incident rencontré :

```text
Permission denied
```

sur `TA_builder_outputs`.

Correction :

```bash
sudo chown -R splunk:splunk /opt/splunk/etc/deployment-apps/TA_builder_outputs
```

---

# 25. Glossaire — PowerShell / Windows administration

## PowerShell

Shell et langage d’administration Windows.

Dans le lab, il sert à :

```text
tester le réseau
contrôler le service UF
lancer des tests de détection
inspecter des logs
exécuter btool
```

---

## `Get-Service`

Commande PowerShell affichant l’état d’un service.

Exemple :

```powershell
Get-Service SplunkForwarder
```

---

## `SplunkForwarder`

Nom du service Windows du Universal Forwarder.

---

## `Test-NetConnection`

Commande PowerShell permettant de tester notamment un port TCP.

Exemple :

```powershell
Test-NetConnection 10.0.0.20 -Port 9997
```

---

## `Get-Content`

Lit un fichier.

Avec :

```text
-Tail 500
```

permet d’afficher ses dernières lignes.

---

## `Select-String`

Recherche un motif textuel dans une sortie PowerShell.

Exemple :

```powershell
Select-String "DeploymentClient|TcpOutputProc"
```

---

# 26. Glossaire — Concepts de diagnostic

## Symptôme

Ce qui est observé.

Exemple :

```text
plus aucun événement Windows récent
```

Ce n’est pas encore la cause.

---

## Cause racine

Problème initial qui explique le symptôme.

Exemples possibles :

```text
UF arrêté
mauvaise destination outputs.conf
réseau coupé
input désactivé
queue saturée
```

---

## Troubleshooting

Méthode de diagnostic structurée.

Logique retenue :

```text
symptôme
→ périmètre
→ hypothèse
→ vérification
→ élimination
→ cause
→ correction
→ validation
```

---

## Validation de bout en bout

Après correction, ne pas seulement vérifier que « le service est revenu ».

Il faut confirmer toute la chaîne concernée.

Exemple :

```text
UF actif
→ port 9997 OK
→ connexion visible
→ nouvel événement indexé
→ fraîcheur normale
→ alerte revenue à l’état attendu
```

---

## Qualité d’intégration

Évaluer non seulement si les événements existent mais s’ils sont correctement exploitables.

Leçon majeure du lab :

```text
événements présents
≠
intégration correcte
```

Il faut aussi vérifier :

```text
source
sourcetype
champs
TA
CIM
```

---

## Observabilité

Capacité à comprendre l’état interne d’un système à partir des données qu’il expose.

Dans le lab, elle repose sur :

```text
_internal
_introspection
metrics.log
splunkd.log
Monitoring Console
dashboards
alertes
```

---

# 27. Les trois détections — rappel express

## DET-001 — PowerShell Encoded Command

Cherche :

```text
powershell.exe
+
-e / -en / -enc / -enco / -encodedcommand
+
chaîne type Base64
```

Data Model :

```text
Endpoint.Processes
```

Tests :

```text
positif : EncodedCommand
négatif : PowerShell normal
```

MITRE principal :

```text
T1059.001
T1027.010
```

---

## DET-002 — Brute force Authentication

Cherche :

```text
Authentication.action="failure"
+
count >= 5
```

Groupement :

```text
user
src
dest
```

Data Model :

```text
Authentication.Authentication
```

MITRE :

```text
TA0006
T1110
T1110.001
```

---

## DET-003 — Explorer spawning command interpreter

Cherche :

```text
parent = explorer.exe
child = cmd.exe OU powershell.exe
```

Data Model :

```text
Endpoint.Processes
```

Tests :

```text
positif : .bat lancé depuis Explorer
négatif : Explorer → Notepad
```

---

# 28. Recherches SPL à garder sous la main

## Vérifier les données Windows

```spl
index=windows earliest=-15m
| stats count by source
```

---

## Fraîcheur

```spl
index=windows earliest=-24h
| stats count latest(_time) AS lastEvent by source
| eval age_seconds=now()-lastEvent
| convert ctime(lastEvent)
| sort - age_seconds
```

---

## Délai d’indexation

```spl
index=windows earliest=-60m
| eval delay_sec=_indextime-_time
| stats
    avg(delay_sec) AS avg_delay
    max(delay_sec) AS max_delay
    perc95(delay_sec) AS p95_delay
  by source
| eval avg_delay=round(avg_delay,2),
       max_delay=round(max_delay,2),
       p95_delay=round(p95_delay,2)
| sort - max_delay
```

---

## Forwarders connectés

```spl
index=_internal source=*metrics.log* group=tcpin_connections
| dedup hostname
| table _time hostname version sourceIp destPort ssl
```

---

## Queues bloquées

```spl
index=_internal source=*metrics.log*
group=queue
blocked=true
earliest=-60m
| stats count latest(_time) AS lastBlocked by host name
```

---

## Endpoint.Processes

```spl
| tstats count
  from datamodel=Endpoint.Processes
  by Processes.dest Processes.user Processes.process_name
```

---

## Détection DET-001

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

## Détection DET-002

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

## Détection DET-003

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

# 29. Commandes essentielles à garder sous la main

## SPLUNK01

```bash
sudo -u splunk /opt/splunk/bin/splunk status
systemctl status Splunkd --no-pager
sudo tail -n 100 /opt/splunk/var/log/splunk/splunkd.log
df -h /
free -h
```

---

## DC01 — réseau et service

```powershell
Get-Service SplunkForwarder
Test-NetConnection 10.0.0.20 -Port 8089
Test-NetConnection 10.0.0.20 -Port 9997
```

---

## DC01 — `btool`

Définir d’abord le chemin réel du Universal Forwarder, par exemple dans une variable :

```powershell
$UF_HOME = "<chemin réel du Universal Forwarder>"
```

Puis :

```powershell
& "$UF_HOME\bin\splunk.exe" btool inputs list --debug
& "$UF_HOME\bin\splunk.exe" btool outputs list --debug
& "$UF_HOME\bin\splunk.exe" btool deploymentclient list --debug
```

---

## DC01 — logs UF

```powershell
Get-Content "$UF_HOME\var\log\splunk\splunkd.log" -Tail 500 |
Select-String "DeploymentClient|TcpOutputProc"
```

---

# 30. Particularités / incidents déjà rencontrés

Cette section est importante lors d’une reprise : certains comportements qui paraîtront étranges ont déjà une histoire.

## 30.1 Sysmon présent mais champs absents

Symptôme :

```text
événements visibles
mais EventCode / Image / CommandLine mal extraits
```

Cause / contexte :

```text
Add-on nécessaire
+
sourcetype forcé trop spécifique
```

Correction :

```text
Splunk Add-on for Microsoft Sysmon
+
XmlWinEventLog
```

---

## 30.2 Security présent mais extraction mauvaise

Même logique.

Un TA maison a été abandonné.

Solution retenue :

```text
Splunk Add-on for Microsoft Windows
+
suppression du sourcetype forcé
```

---

## 30.3 PowerShell

Les sourcetypes forcés ont également été retirés.

Logging activé :

```text
4104 Script Block
4103 Module
```

---

## 30.4 Package Sysmon sur UF

L’installation CLI locale de l’UF posait un problème d’authentification.

Le package `.spl` a donc été extrait manuellement côté forwarder.

---

## 30.5 `outputs.conf` centralisé mais non appliqué

`btool --debug` montrait encore :

```text
etc/system/local/outputs.conf
```

La version dans l’app Deployment Server ne pouvait donc pas gagner.

Leçon :

> toujours vérifier la provenance effective.

---

## 30.6 Permission denied sur Deployment App

Dossier appartenant à :

```text
root:root
```

Correction :

```bash
sudo chown -R splunk:splunk ...
```

---

## 30.7 `round` utilisé comme commande

Erreur :

```text
Unknown search command 'round'
```

Correction :

```text
round() = fonction
à utiliser dans eval
```

---

## 30.8 Icône Splunk Health cassée

Erreur :

```text
The app "system" is not available
```

Le projet n’a pas été bloqué dessus.

Monitoring Console et les contrôles CLI ont été privilégiés.

---

## 30.9 Scheduler dégradé

Observation :

```text
2/2 CPU
Skip Ratio ≈ 44,88 %
929 recherches skipped dans l’historique
```

Ce point est conservé pour le troubleshooting / performance.

Il n’est pas encore traité comme une cause racine démontrée.

---

## 30.10 WARNs dans `splunkd.log`

Des warnings non bloquants ont été vus :

```text
structured_data_service
CIM acceleration saved searches introuvables
deprecated capabilities
LineBreakingProcessor / lignes > 10000 octets
```

Leçon :

> ne pas confondre présence d’un WARN et panne de la plateforme.

---

# 31. Ce que chaque document de l’étape 13 doit t’apporter

## `13.1_Strategie_Mise_Sous_Supervision.md`

À lire pour répondre à :

> Qu’est-ce qu’on surveille et pourquoi ?

---

## `13.2_Runbook_Splunk_Builder_v1.md`

À lire pour répondre à :

> J’ai un incident : dans quel ordre je diagnostique ?

---

## `13.3_Documentation_Regles_Detection.md`

À lire pour répondre à :

> Comment fonctionnent exactement nos trois règles ?

---

## `13.4_Architecture_Planning_Builder.md`

À lire pour répondre à :

> Comment le lab est-il construit et comment les composants communiquent-ils ?

---

## `13.5_Assemblage_Controle_Livrables.md`

À lire pour répondre à :

> Qu’est-ce qui est considéré comme validé et quelles sont les limites ?

---

## `13.6_Memo_Glossaire_Splunk_Builder.md`

Présent document.

À lire pour répondre à :

> C’était quoi déjà ce terme / ce port / cette commande / ce composant ?

---

# 32. Mini FAQ de reprise

## Où sont les événements Windows ?

```text
index=windows
```

## Quel serveur reçoit les données ?

```text
SPLUNK01
10.0.0.20
9997/TCP
```

## Quel agent collecte sur DC01 ?

```text
Splunk Universal Forwarder
```

## Où est défini ce que l’UF collecte ?

```text
TA_builder_windows
→ inputs.conf
```

## Où est définie la destination ?

```text
TA_builder_outputs
→ outputs.conf
```

## Comment savoir quel `outputs.conf` gagne vraiment ?

```text
btool outputs list --debug
```

## Où chercher les erreurs internes Splunk ?

```text
_internal
splunkd.log
metrics.log
```

## Quels Data Models sont utilisés ?

```text
Endpoint.Processes
Authentication.Authentication
```

## Pourquoi utiliser `tstats` ?

Pour interroger efficacement les Data Models / summaries plutôt que reconstruire toute la logique source à chaque règle.

## Quel dashboard avons-nous créé ?

```text
Builder - Splunk Platform Health
```

## Quelle alerte surveille l’arrêt de l’ingestion Windows ?

```text
LAB - Windows ingestion stale
```

## Quel point reste techniquement à faire ?

```text
Étape 12
pannes volontaires + troubleshooting
```

---

# 33. Glossaire alphabétique express

Cette section sert d’index rapide.

| Terme | Définition courte |
|---|---|
| Accélération | Pré-calcul de Data Models pour accélérer certaines recherches |
| Active Directory | Annuaire Microsoft hébergé sur DC01 |
| Add-on | App Splunk technique apportant collecte/extractions/connaissances |
| Agent Management | Interface de gestion Deployment Server |
| Alert | Recherche pouvant déclencher une action/occurrence |
| API | Interface de programmation |
| Authentication | Data Model CIM pour les authentifications |
| Baseline | Référence initiale de comportement |
| `blocked=true` | Indication de queue bloquée dans certaines métriques |
| `btool` | Outil montrant la configuration effective |
| Bucket | Unité de stockage interne d’un index |
| CIM | Common Information Model |
| CLI | Interface en ligne de commande |
| `count` | Nombre de résultats / événements |
| Cron | Syntaxe de planification |
| Data Model | Modèle logique normalisé |
| DC01 | Windows Server principal du lab, `10.0.0.5` |
| Deployment App | App distribuée par Deployment Server |
| Deployment Client | Client recevant des apps d’un DS |
| Deployment Server | Serveur central distribuant les configs |
| Detection Engineering | Ingénierie de règles de détection |
| DHCP | Attribution automatique d’adresses, désactivée ici |
| DNS | Résolution de noms |
| Endpoint.Processes | Data Model des processus |
| Event | Unité de donnée Splunk |
| EventCode | Identifiant de type d’événement Windows |
| False Positive | Alerte correspondant à une activité légitime |
| Fired Alert | Occurrence réellement déclenchée d’une alerte |
| Forwarder | Agent transmettant des données |
| Forwarder Monitoring | Vue de santé des forwarders |
| Freshness | Âge du dernier événement |
| Host | Machine associée à un événement |
| HTTP 200 | Requête API réussie |
| HTTP 401 | Authentification/autorisation refusée |
| Index | Espace logique de stockage Splunk |
| `index=windows` | Index principal de télémétrie du lab |
| Indexer | Rôle qui stocke/indexe les événements |
| Indexing latency | Délai `_indextime - _time` |
| `inputs.conf` | Définit principalement quoi collecter |
| `isDone` | Search Job terminé ou non |
| JSON | Format de réponse de l’API |
| LAN | Réseau local |
| MITRE ATT&CK | Base de connaissances des techniques adverses |
| Monitoring Console | Console de santé Splunk |
| NAT | Traduction d’adresses réseau |
| Non-régression | Vérifier qu’une modification ne casse pas l’existant |
| Normalisation | Mise en forme commune des données |
| `_indextime` | Heure d’indexation |
| `_internal` | Index des logs internes Splunk |
| `_introspection` | Données d’instrumentation / ressources Splunk |
| `_time` | Heure logique de l’événement |
| `outputs.conf` | Définit principalement où envoyer |
| pfSense | Routeur / firewall du lab |
| Platform Alert | Alerte de santé Splunk |
| Polling | Interrogation périodique d’un job |
| PowerShell | Shell Windows et source de télémétrie |
| Receiver | Splunk acceptant les données UF |
| REST API | API HTTP de Splunk |
| Saved Search | Recherche enregistrée |
| Scheduler | Planifie les recherches |
| Search Head | Rôle d’exécution des recherches |
| Search Job | Exécution d’une recherche via API |
| Security | Journal Windows de sécurité |
| Server Class | Groupe de clients/apps du Deployment Server |
| SID | Identifiant d’un Search Job |
| Skip Ratio | Taux de recherches planifiées skipped |
| SOAR | Orchestration / automatisation / réponse sécurité |
| Source | Origine logique de la donnée |
| Sourcetype | Type / interprétation Splunk d’une donnée |
| SPL | Langage de recherche Splunk |
| SPLUNK01 | Serveur Splunk du lab, `10.0.0.20` |
| `splunkd` | Processus principal Splunk |
| `splunkd.log` | Log principal Splunk |
| Standalone | Instance unique remplissant plusieurs rôles |
| Sysmon | Télémétrie avancée Windows |
| `TA_builder_outputs` | App définissant où forwarder |
| `TA_builder_windows` | App définissant quoi collecter |
| TCP | Protocole réseau fiable |
| `TcpOutputProc` | Composant de sortie TCP du forwarder |
| Test négatif | Test censé ne pas déclencher |
| Test positif | Test censé déclencher |
| `tstats` | Recherche optimisée sur Data Models |
| Tuning | Ajustement d’une règle |
| Universal Forwarder | Agent Splunk de collecte/transmission |
| Whitelist | Exclusion légitime documentée |
| Windows Event Log | Journaux natifs Windows |
| `XmlWinEventLog` | Sourcetype Windows XML utilisé dans le lab |

---

# 34. Carte mentale finale

```text
                           LAB SPLUNK BUILDER
                                  │
             ┌────────────────────┼────────────────────┐
             │                    │                    │
             ▼                    ▼                    ▼
       INFRASTRUCTURE          DONNÉES             ADMINISTRATION
       pfSense                 Security            .conf
       DC01                    Sysmon              btool
       SPLUNK01                PowerShell          Deployment Server
       réseau                  index=windows       Server Class
             │                    │                    │
             └──────────────┬─────┴──────────────┬────┘
                            │                    │
                            ▼                    ▼
                           CIM               SUPERVISION
                    Endpoint.Processes       _internal
                    Authentication           metrics.log
                            │                Monitoring Console
                            ▼                    │
                        DÉTECTIONS               │
                   DET-001 / 002 / 003           │
                            │                    │
                            └─────────┬──────────┘
                                      ▼
                                EXPLOITATION
                                alertes
                                API REST
                                Python
                                troubleshooting
                                runbook
                                documentation
```

---

# 35. Phrase à retenir

Si tout le reste est oublié, le lab repose sur cette logique :

> **Savoir d’où vient la donnée, comment elle arrive, comment Splunk l’interprète, comment on la transforme en détection, et comment on vérifie que toute cette chaîne continue réellement de fonctionner.**

C’est le fil conducteur de tout le projet.

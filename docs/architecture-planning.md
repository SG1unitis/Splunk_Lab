# Architecture & planning Builder — Lab Splunk

**Version :** 1.0  
**Date :** 17 août 2026  
**Statut :** architecture « as built » + planning de réalisation et d’exploitation  
**Périmètre :** Lab Splunk Builder orienté intégration, détection, administration, supervision et industrialisation

---

# 1. Objectif

Ce document présente :

1. l’architecture réellement mise en place dans le lab ;
2. les flux techniques principaux ;
3. l’organisation logique Splunk ;
4. l’architecture de déploiement centralisé ;
5. l’architecture de supervision ;
6. le planning de réalisation du lab ;
7. un cycle de travail Builder réutilisable.

Le document décrit l’existant. Il ne présente pas une architecture de production fictive.

---

# 2. Architecture réseau — as built

```text
                         VirtualBox
                             │
                             │ NAT
                             ▼
                      ┌─────────────┐
                      │   pfSense   │
                      │ WAN : NAT   │
                      │ LAN :       │
                      │ 10.0.0.1/24 │
                      └──────┬──────┘
                             │
                    Réseau interne / LAN
                             │
        ┌────────────────────┼─────────────────────┐
        │                    │                     │
        ▼                    ▼                     ▼
┌──────────────┐     ┌──────────────┐      ┌─────────────────┐
│    DC01      │     │ Win Client   │      │    SPLUNK01     │
│ 10.0.0.5     │     │ 10.0.0.10   │      │ 10.0.0.20       │
│              │     │              │      │ Ubuntu 24.04    │
│ AD / DNS     │     │ Domaine      │      │ Splunk Ent.     │
│ corpo.local  │     │ corpo.local  │      │ 10.4.1          │
│ Sysmon       │     │              │      │                 │
│ Splunk UF    │     │              │      │ :8000 Web       │
└──────┬───────┘     └──────────────┘      │ :8089 Mgmt/API  │
       │                                    │ :9997 Receiver  │
       └───────────────────────────────────►└─────────────────┘
                 événements Windows
                    TCP/9997
```

## Paramètres principaux

| Composant | Adresse / rôle |
|---|---|
| pfSense | `10.0.0.1/24`, passerelle du LAN |
| DC01 | `10.0.0.5`, AD/DNS, source Windows, Universal Forwarder |
| Poste Windows | `10.0.0.10`, membre du domaine |
| SPLUNK01 | `10.0.0.20`, Splunk Enterprise |
| Domaine | `corpo.local` |
| DHCP | désactivé |

---

# 3. Flux réseau principaux

| Source | Destination | Port | Usage |
|---|---|---:|---|
| DC01 / UF | SPLUNK01 | `9997/TCP` | forwarding des événements |
| DC01 / Deployment Client | SPLUNK01 | `8089/TCP` | management / Deployment Server |
| Administrateur | SPLUNK01 | `8000/TCP` | Splunk Web |
| Scripts / API | SPLUNK01 | `8089/TCP` | REST API Splunk |

## Séparation fonctionnelle des ports

```text
8000  = interface Web
8089  = management + REST API + Deployment Server
9997  = réception des Universal Forwarders
```

---

# 4. Chaîne de collecte et d’exploitation

```text
┌──────────────────────────────┐
│           DC01               │
│                              │
│ Windows Security             │
│ Sysmon                       │
│ PowerShell Operational       │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Splunk Universal Forwarder   │
│                              │
│ TA_builder_windows           │
│ → QUOI collecter             │
│                              │
│ TA_builder_outputs           │
│ → OÙ envoyer                 │
└──────────────┬───────────────┘
               │ TCP/9997
               ▼
┌──────────────────────────────┐
│          SPLUNK01            │
│                              │
│ Splunk Enterprise            │
│ index=windows                │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Intégration / connaissances  │
│                              │
│ Splunk Add-on for Windows    │
│ Splunk Add-on for Sysmon     │
│ Splunk CIM Add-on            │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Normalisation CIM      │
│                              │
│ Endpoint.Processes           │
│ Authentication.Authentication│
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Couche détection       │
│                              │
│ DET-001 PowerShell Encoded   │
│ DET-002 Brute Force          │
│ DET-003 Explorer → Shell     │
└──────────────┬───────────────┘
               │
       ┌───────┼─────────┐
       │       │         │
       ▼       ▼         ▼
   Alertes   API REST   Supervision
             / Python   / Dashboard
```

---

# 5. Sources Windows intégrées

## 5.1 Windows Security

```text
Source logique : Security
Index          : windows
Format final   : XmlWinEventLog
```

Fonctions utilisées :

- authentification ;
- échecs de connexion ;
- normalisation `Authentication`.

## 5.2 Sysmon

```text
Canal : Microsoft-Windows-Sysmon/Operational
Index : windows
```

Champs validés :

- `EventCode`
- `User`
- `ParentImage`
- `Image`
- `CommandLine`
- `ProcessId`

Usage principal :

- création de processus ;
- relations parent/enfant ;
- détection PowerShell ;
- normalisation `Endpoint.Processes`.

## 5.3 PowerShell

```text
Canal : Microsoft-Windows-PowerShell/Operational
Index : windows
```

Journalisation activée :

- Script Block Logging — EventCode `4104`
- Module Logging — EventCode `4103`

Champs observés :

- `ScriptBlockText`
- `Payload`

---

# 6. Architecture Splunk logique

## 6.1 Index

Index dédié :

```text
windows
```

Configuration initiale :

```ini
[windows]
homePath = $SPLUNK_DB/windows/db
coldPath = $SPLUNK_DB/windows/colddb
thawedPath = $SPLUNK_DB/windows/thaweddb
maxTotalDataSizeMB = 10000
```

## 6.2 Sources internes utilisées

```text
_internal
_introspection
splunkd.log
metrics.log
```

Elles servent à diagnostiquer et superviser Splunk lui-même.

## 6.3 Add-ons

Éléments installés et exploités :

```text
Splunk Add-on for Microsoft Windows
Splunk Add-on for Microsoft Sysmon
Splunk Common Information Model Add-on
```

## 6.4 Data Models validés

```text
Endpoint.Processes
Authentication.Authentication
```

L’accélération a été activée sur `Endpoint`.

---

# 7. Architecture Deployment Server

L’administration du Universal Forwarder a été centralisée.

```text
SPLUNK01
│
└── Deployment Server / Agent Management
    │
    └── SC_Windows_DC
        │
        └── DC01
            │
            ├── TA_builder_windows
            │   └── local/inputs.conf
            │
            └── TA_builder_outputs
                └── local/outputs.conf
```

## Responsabilités des apps

### `TA_builder_windows`

```text
QUOI collecter
```

Contient la configuration des inputs Windows.

### `TA_builder_outputs`

```text
OÙ envoyer
```

Contient la destination :

```ini
[tcpout]
defaultGroup = splunk_indexers

[tcpout:splunk_indexers]
server = 10.0.0.20:9997
```

## Server Class

```text
SC_Windows_DC
```

Cible :

```text
DC01
```

## Cycle de déploiement validé

```text
1. modification côté SPLUNK01
2. reload Deployment Server
3. distribution à DC01
4. application côté UF
5. contrôle avec btool
6. contrôle de l’ingestion
```

Un test de mise à jour `1.0.0 → 1.0.1` et une comparaison SHA-256 ont été réalisés.

---

# 8. Précédence de configuration

Un point important du lab a été la migration d’un `outputs.conf` local vers une app gérée par Deployment Server.

Avant migration, `btool --debug` montrait comme source effective :

```text
etc/system/local/outputs.conf
```

Après suppression de l’ancienne configuration active :

```text
etc/apps/TA_builder_outputs/local/outputs.conf
```

Ordre de précédence utilisé pour le raisonnement :

```text
system/local
    ↓
apps/*/local
    ↓
apps/*/default
    ↓
system/default
```

Le principe opérationnel est :

> toujours contrôler la configuration effective avec `btool --debug`, pas seulement le fichier que l’on vient d’éditer.

---

# 9. Architecture des détections

```text
          TÉLÉMÉTRIE
               │
               ▼
        NORMALISATION CIM
               │
      ┌────────┴─────────┐
      │                  │
      ▼                  ▼
Endpoint.Processes   Authentication
      │                  │
      ├──────┐           │
      │      │           │
      ▼      ▼           ▼
   DET-001 DET-003     DET-002
      │      │           │
      └──────┴─────┬─────┘
                   ▼
             Saved Searches
                   │
                   ▼
                Alertes
```

## Règles validées

### DET-001

```text
PowerShell Encoded Command
```

- test positif ;
- test négatif ;
- alerte déclenchée ;
- sévérité Medium.

### DET-002

```text
Detecting brute force attempts
```

- seuil `>= 5` ;
- fenêtre 5 minutes ;
- alerte déclenchée ;
- sévérité Medium.

### DET-003

```text
Explorer spawning command interpreter
```

- test positif ;
- test négatif ;
- déclenchement confirmé.

---

# 10. Architecture API / automatisation

Splunk REST API a été testée sur :

```text
https://SPLUNK01:8089
```

Fonctions validées :

```text
server/info
search/jobs
saved searches
fired alerts
results d’une fired alert via SID
```

Cycle d’un Search Job :

```text
POST search/jobs
      │
      ▼
     SID
      │
      ▼
polling isDone
      │
      ▼
GET results
```

Un script Python a été utilisé pour automatiser ce cycle.

## Usage retenu

L’API est pertinente pour :

- automatisation ;
- mini-SOAR ;
- inventaire en masse ;
- intégration externe ;
- administration scriptée.

Splunk Web reste plus adapté à l’investigation manuelle ponctuelle.

---

# 11. Architecture de supervision

```text
                    Builder - Splunk Platform Health
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                         │
        ▼                         ▼                         ▼
   Plateforme                Collecte / UF              Ingestion
   Splunkd                   Forwarder Monitoring       fraîcheur
   ressources                tcpin_connections          débit
   _internal                                            délai
        │                         │                         │
        └─────────────────────────┼─────────────────────────┘
                                  │
                                  ▼
                             Performance
                              queues
                             scheduler
                                  │
                                  ▼
                               Alertes
```

## Dashboard

Dashboard créé :

```text
Builder - Splunk Platform Health
```

Panels :

1. fraîcheur des sources Windows ;
2. forwarders connectés ;
3. erreurs Splunk ;
4. queues bloquées ;
5. débit de `index=windows` ;
6. délai d’indexation.

## Alertes de plateforme

Configurées :

```text
Missing forwarders
Saturated Event-Processing Queues
LAB - Windows ingestion stale
```

## Point de capacité observé

Scheduler Activity :

```text
Skip Ratio ≈ 44,88 %
929 recherches skipped dans l’historique observé
VM à ressources limitées
```

Ce point est conservé comme sujet de troubleshooting/performance et ne doit pas être présenté comme une cause racine déjà démontrée.

---

# 12. Vue consolidée de l’architecture

```text
                         ┌──────────────────────┐
                         │      pfSense         │
                         │    10.0.0.1/24       │
                         └──────────┬───────────┘
                                    │
              ┌─────────────────────┼──────────────────────┐
              │                     │                      │
              ▼                     ▼                      ▼
        ┌───────────┐         ┌───────────┐          ┌───────────────┐
        │   DC01    │         │ WinClient │          │   SPLUNK01    │
        │ 10.0.0.5  │         │10.0.0.10  │          │ 10.0.0.20    │
        └─────┬─────┘         └───────────┘          └───────┬───────┘
              │                                               │
       Windows logs                                           │
              │                                               │
              ▼                                               │
      ┌──────────────┐                                        │
      │ Splunk UF    │                                        │
      │              │                                        │
      │ inputs.conf  │◄──── Deployment Server :8089 ─────────┤
      │ outputs.conf │                                        │
      └──────┬───────┘                                        │
             │ TCP/9997                                       │
             └───────────────────────────────────────────────►│
                                                             ▼
                                                     ┌────────────────┐
                                                     │ index=windows  │
                                                     └───────┬────────┘
                                                             │
                                   ┌─────────────────────────┼────────────────────┐
                                   │                         │                    │
                                   ▼                         ▼                    ▼
                            Windows/Sysmon TAs          CIM Data Models        _internal
                                   │                         │                 metrics.log
                                   │                         │                 splunkd.log
                                   ▼                         ▼                    │
                            champs exploitables         tstats / SPL              │
                                                             │                    │
                                     ┌───────────────────────┼─────────────┐      │
                                     │                       │             │      │
                                     ▼                       ▼             ▼      ▼
                                 Détections                Alertes       API   Monitoring
                                     │                                   REST   Console
                                     │                                          │
                                     └───────────────────────────────┬──────────┘
                                                                     ▼
                                                        Builder Platform Health
```

---

# 13. Planning global du lab

Le planning ci-dessous reflète l’ordre réel de construction.

| Étape | Bloc | Résultat / objectif | État |
|---:|---|---|---|
| 1–5 | Infrastructure / Splunk / UF / ingestion | Installer le socle et faire circuler les premières données | ✅ Terminé |
| 6 | Qualité d’intégration Windows | Corriger sources, sourcetypes, TAs et extractions | ✅ Terminé |
| 7 | CIM / Data Models / accélération | Normaliser Endpoint et Authentication | ✅ Terminé |
| 8 | Détections | Construire et tester trois règles | ✅ Terminé |
| 9 | REST API | Search Jobs, alertes, Python, automatisation | ✅ Terminé |
| 10 | Deployment Server | Centraliser inputs/outputs et gérer le cycle de vie | ✅ Terminé |
| 11 | Supervision plateforme | UF, ingestion, indexes, scheduler, Monitoring Console | ✅ Terminé |
| 12 | Pannes volontaires / troubleshooting | Diagnostiquer des défauts contrôlés à l’aveugle | ⏸ En pause |
| 13 | Livrables Builder | Formaliser stratégie, runbook, règles, architecture | ✅ Terminé |
| 14 | GitHub / portfolio | Transformer le lab en preuve publique structurée | ✅ Terminé |
| 15 | Synthèse compétences ↔ réalisations | Relier une fiche de poste aux réalisations concrètes du lab | ⏳ Hors périmètre du dépôt |

---

# 14. État détaillé de l’étape 13

```text
13.1 Stratégie de mise sous supervision    ✅
13.2 Runbook Builder V1                    ✅
13.3 Documentation des règles             ✅
13.4 Architecture + planning Builder       ✅ présent document
13.5 Assemblage / contrôle des livrables   ✅
```

Le runbook restera en V1 tant que l’étape 12 n’aura pas été réellement rejouée.

---

# 15. Planning Builder réutilisable

Au-delà de la roadmap du lab, le travail réalisé permet de formaliser un cycle de mise sous supervision et de détection.

```text
1. CADRER
   besoin / source / risque / périmètre
             │
             ▼
2. ONBOARDER
   collecte / UF / inputs / outputs
             │
             ▼
3. VALIDER LA DONNÉE
   source / sourcetype / champs / fraîcheur
             │
             ▼
4. NORMALISER
   CIM / Data Models / tags
             │
             ▼
5. CONSTRUIRE LA DÉTECTION
   SPL / tstats / seuil / contexte
             │
             ▼
6. TESTER
   positif / négatif / baseline
             │
             ▼
7. DÉPLOYER
   saved search / alerte / cadence
             │
             ▼
8. SUPERVISER
   ingestion / UF / queues / scheduler
             │
             ▼
9. TUNER
   faux positifs réels / whitelist justifiée
             │
             ▼
10. NON-RÉGRESSION
    vérifier que les changements ne cassent pas le signal
             │
             ▼
11. DOCUMENTER
    règle / runbook / architecture / historique
             │
             ▼
12. AMÉLIORER
    retour analystes / incidents / nouvelles sources
```

---

# 16. Planning type pour une nouvelle source

## Phase A — Préparation

Livrables :

```text
source identifiée
propriétaire identifié
cas d’usage
volume attendu
événements nécessaires
ports / prérequis
```

## Phase B — Intégration

Actions :

```text
configurer la collecte
configurer le forwarding
créer / choisir l’index
installer le TA nécessaire
vérifier source et sourcetype
```

Critère de sortie :

> événements présents et exploitables.

## Phase C — Qualité

Contrôles :

```text
champs clés
horodatage
host
source
sourcetype
volume
fraîcheur
```

Critère de sortie :

> la donnée est suffisamment fiable pour construire une logique de détection.

## Phase D — Normalisation

Actions :

```text
mapping CIM
tags
Data Models
validation tstats
```

Critère de sortie :

> les champs nécessaires sont disponibles dans le modèle attendu.

## Phase E — Détection

Actions :

```text
définition du comportement
SPL
test positif
test négatif
MITRE
sévérité
fenêtre
cadence
```

Critère de sortie :

> signal fonctionnel reproductible.

## Phase F — Mise en exploitation

Actions :

```text
saved search
alerte
dashboard si nécessaire
documentation
runbook
```

## Phase G — Suivi

Actions :

```text
surveiller la fraîcheur
surveiller les déclenchements
mesurer les faux positifs
tuner sur preuves
retester
versionner
```

---

# 17. Planning type pour modifier une règle

```text
Demande de modification
        │
        ▼
Identifier le motif
        │
        ├── nouveau besoin
        ├── faux positif réel
        ├── changement de source
        └── optimisation
        │
        ▼
Modifier SPL / seuil / filtre
        │
        ▼
Test positif
        │
        ▼
Test négatif
        │
        ▼
Comparer avant / après
        │
        ▼
Déployer
        │
        ▼
Surveiller
        │
        ▼
Documenter la version
```

## Règle de whitelisting

Aucune whitelist ne doit être créée uniquement parce qu’un événement « paraît légitime ».

Une exclusion doit être justifiée par :

```text
preuve de légitimité
+ périmètre minimal
+ impact mesuré
+ test de non-régression
```

---

# 18. Dépendances critiques

| Dépendance | Impact si défaillante |
|---|---|
| DC01 / source Windows | perte de télémétrie |
| Splunk Universal Forwarder | perte ou retard de forwarding |
| réseau vers `9997` | interruption du transport |
| `TA_builder_windows` | perte / modification de collecte |
| `TA_builder_outputs` | mauvaise destination |
| TAs Windows / Sysmon | dégradation des extractions |
| CIM | tstats/détections normalisées impactées |
| SPLUNK01 | ingestion, recherche, API, monitoring indisponibles |
| scheduler | saved searches/alertes potentiellement non exécutées |

---

# 19. Points de contrôle avant changement

Avant une modification Builder :

```text
1. sauvegarder / versionner l’existant
2. identifier le fichier ou l’app responsable
3. relever la configuration effective avec btool
4. définir le résultat attendu
5. préparer un test positif
6. préparer un contrôle négatif si pertinent
7. appliquer le changement
8. vérifier la propagation
9. vérifier l’ingestion
10. vérifier la détection
11. documenter
```

---

# 20. Limites de l’architecture

Ce lab est volontairement simplifié.

Il ne comporte pas :

- cluster d’indexers ;
- Search Head Cluster ;
- Heavy Forwarder dédié ;
- haute disponibilité ;
- redondance réseau ;
- architecture multisite ;
- données de production ;
- équipe SOC réelle avec workflows de tickets ;
- charge représentative d’une grande plateforme.

Par conséquent, le lab démontre :

```text
méthode
compréhension des composants
intégration
normalisation
détection
administration
supervision
automatisation
documentation
```

mais pas une expérience de dimensionnement ou d’exploitation d’une architecture Splunk distribuée de production.

---

# 21. Résultat Builder démontré

La valeur du lab repose sur l’enchaînement complet :

```text
Infrastructure
    ↓
Universal Forwarder
    ↓
Data onboarding
    ↓
Qualité d’intégration
    ↓
CIM / Data Models
    ↓
Détection
    ↓
Tests
    ↓
Alerting
    ↓
REST API
    ↓
Deployment Server
    ↓
Monitoring
    ↓
Troubleshooting
    ↓
Documentation / industrialisation
```

L’étape 12 reste à reprendre pour compléter la partie troubleshooting par des incidents réellement injectés et résolus.

---

# 22. État documentaire

La documentation Builder est assemblée et cohérente avec l’état actuel du lab.

Reste volontairement ouvert :

```text
Pannes volontaires / troubleshooting à l’aveugle
→ à rejouer pour enrichir le runbook avec des symptômes et causes racines réellement observés
```

Le dépôt public conserve cette limite explicitement plutôt que de présenter des scénarios non exécutés comme validés.

# Splunk Builder Lab — Windows Detection Engineering & Platform Supervision

Home lab construit pour travailler une chaîne Splunk de bout en bout : collecte Windows, qualité d’intégration, normalisation CIM, détection, alerting, API REST, administration centralisée des Universal Forwarders et supervision de la plateforme.

> **Statut :** chaîne Builder principale implémentée et documentée.  
> **À reprendre :** scénarios contrôlés de panne / troubleshooting à l’aveugle.  
> **Runbook :** V1 opérationnelle, à enrichir avec les incidents réellement rejoués.

## Objectifs

Ce projet vise à démontrer une méthode Builder reproductible :

```text
Source
→ collecte
→ forwarding
→ indexation
→ qualité des données
→ normalisation CIM
→ détection
→ test
→ alerting
→ supervision
→ administration centralisée
→ documentation
```

Il ne cherche pas à simuler artificiellement une architecture Splunk distribuée de production.

## Architecture

```mermaid
flowchart LR
    P[pfSense<br/>10.0.0.1/24]
    D[DC01<br/>10.0.0.5<br/>AD / DNS / Sysmon / UF]
    W[Windows Client<br/>10.0.0.10]
    S[SPLUNK01<br/>10.0.0.20<br/>Splunk Enterprise 10.4.1]

    P --- D
    P --- W
    P --- S

    D -->|Windows Security / Sysmon / PowerShell| UF[Splunk Universal Forwarder]
    UF -->|TCP 9997| S
    S -->|TCP 8089<br/>Deployment Server| UF
```

### Ports principaux

| Port | Rôle |
|---:|---|
| `8000/TCP` | Splunk Web |
| `8089/TCP` | management, REST API, Deployment Server |
| `9997/TCP` | réception des événements Universal Forwarder |

## Sources intégrées

- Windows Security
- Microsoft Sysmon
- Microsoft-Windows-PowerShell/Operational
- `index=windows`

L’intégration a été corrigée pour obtenir des événements exploitables, avec notamment `XmlWinEventLog` et les Add-ons adaptés.

## Normalisation CIM

Data Models réellement exploités :

- `Endpoint.Processes`
- `Authentication.Authentication`

L’objectif est de séparer la logique de détection du format brut d’une source donnée.

## Détections

| ID | Détection | Logique |
|---|---|---|
| `DET-001` | PowerShell Encoded Command | `powershell.exe` + argument `EncodedCommand` |
| `DET-002` | Brute Force Authentication | au moins 5 échecs regroupés par `user/src/dest` |
| `DET-003` | Explorer spawning command interpreter | `explorer.exe` → `cmd.exe` ou `powershell.exe` |

Les règles ont été testées dans le lab avec des scénarios contrôlés. Les fichiers SPL sont disponibles dans [`detections/`](detections/).

## Deployment Server

La configuration du Universal Forwarder est administrée centralement depuis SPLUNK01.

```text
SPLUNK01
└── Deployment Server / Agent Management
    └── SC_Windows_DC
        └── DC01
            ├── TA_builder_windows
            │   └── inputs.conf
            └── TA_builder_outputs
                └── outputs.conf
```

Principe retenu :

```text
TA_builder_windows = QUOI collecter
TA_builder_outputs = OÙ envoyer
```

Une migration d’une configuration locale vers une Deployment App a permis de travailler concrètement la précédence Splunk et `btool --debug`.

## Supervision

Éléments mis en place :

- Monitoring Console
- Forwarder Monitoring
- `_internal`
- `_introspection`
- `splunkd.log`
- `metrics.log`
- Platform Alert `Missing forwarders`
- Platform Alert `Saturated Event-Processing Queues`
- alerte personnalisée `LAB - Windows ingestion stale`
- dashboard `Builder - Splunk Platform Health`

Le dashboard suit notamment :

1. fraîcheur des sources Windows ;
2. forwarders connectés ;
3. erreurs Splunk ;
4. queues bloquées ;
5. débit de `index=windows` ;
6. délai d’indexation.


## Preuves sélectionnées

Les captures ci-dessous proviennent du lab réel ; le dossier [`evidence/`](evidence/) contient l’ensemble des preuves retenues.

**Ingestion Windows multi-sources — Security, Sysmon et PowerShell**

![Ingestion Windows multi-sources](evidence/01-ingestion-windows-multisources.png)

**Normalisation CIM — `Endpoint.Processes` interrogé avec `tstats`**

![CIM Endpoint Processes](evidence/02-cim-endpoint-processes-tstats.png)

**Administration centralisée — `SC_Windows_DC` cible DC01 et distribue les deux apps Builder**

![Deployment Server](evidence/04-deployment-server-sc-windows-dc.png)

**Détection — historique réel de déclenchement de `PowerShell Encoded Command`**

![Triggered alert](evidence/05-det001-trigger-history.png)

**Supervision — dashboard `Builder - Splunk Platform Health`**

![Platform Health Dashboard](evidence/06-platform-health-dashboard.png)


## REST API

L’API Splunk sur `8089/TCP` a été utilisée pour :

- lire `server/info` ;
- créer des Search Jobs ;
- suivre un `SID` jusqu’à `isDone=1` ;
- récupérer les résultats ;
- inventorier des saved searches ;
- lire les fired alerts ;
- relier une fired alert aux résultats du Search Job associé.

Voir [`api/README.md`](api/README.md).

## Repository

```text
splunk-builder-lab/
├── README.md
├── docs/
│   ├── architecture-planning.md
│   ├── supervision-strategy.md
│   ├── runbook.md
│   ├── detection-rules.md
│   └── glossary.md
├── configs/
│   ├── TA_builder_windows/local/inputs.conf
│   ├── TA_builder_outputs/local/outputs.conf
│   ├── TA_lab_indexes/local/indexes.conf
│   └── deploymentclient.conf
├── detections/
│   ├── DET-001-powershell-encoded-command.spl
│   ├── DET-002-brute-force-authentication.spl
│   └── DET-003-explorer-spawning-shell.spl
├── spl/
│   ├── ingestion-freshness.spl
│   ├── indexing-delay.spl
│   ├── connected-forwarders.spl
│   └── blocked-queues.spl
├── api/
│   └── README.md
└── evidence/
    └── README.md
```

## Documentation

- [Architecture & planning](docs/architecture-planning.md)
- [Stratégie de supervision](docs/supervision-strategy.md)
- [Runbook de diagnostic — V1](docs/runbook.md)
- [Documentation des règles](docs/detection-rules.md)
- [Mémo / glossaire](docs/glossary.md)

## Points techniques travaillés

- Universal Forwarder
- `inputs.conf`, `outputs.conf`, `indexes.conf`, `deploymentclient.conf`
- précédence des configurations Splunk
- `btool --debug`
- Deployment Server / Agent Management / Server Class
- Windows Event Logs / Sysmon / PowerShell
- Add-ons Splunk
- CIM / Data Models / `tstats`
- SPL
- tests positifs et négatifs
- MITRE ATT&CK
- saved searches / scheduled alerts
- REST API / Search Jobs / SID
- Monitoring Console
- `_internal`, `_introspection`, `metrics.log`, `splunkd.log`
- supervision de la fraîcheur, du forwarding, des queues et du scheduler

## Limites assumées

Ce projet est un **home lab standalone**. Il ne revendique pas :

- un cluster d’indexers ;
- un Search Head Cluster ;
- de la haute disponibilité ;
- un dimensionnement industriel ;
- du tuning sur trafic de production réel ;
- une mesure long terme des faux positifs.

Les détections doivent donc être comprises comme :

> **Validated in lab — production tuning required.**

## Roadmap

- [x] Infrastructure / Splunk / Universal Forwarder
- [x] Ingestion Windows
- [x] Qualité d’intégration et Add-ons
- [x] CIM / Data Models
- [x] Détections
- [x] REST API
- [x] Deployment Server
- [x] Supervision de la plateforme
- [ ] Pannes volontaires / troubleshooting à l’aveugle — à reprendre
- [x] Documentation Builder
- [x] Preuves visuelles GitHub
- [ ] Enrichir le runbook avec les incidents réellement rejoués

## Note de sécurité

Les fichiers de configuration publiés ici correspondent à un réseau de laboratoire privé RFC1918. Aucun mot de passe, token, certificat privé ou secret ne doit être ajouté au dépôt.

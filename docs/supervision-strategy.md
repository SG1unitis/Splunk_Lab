# 13.1 — Stratégie de mise sous supervision — Lab Splunk Builder

**Version :** 1.0  
**Date :** 17 août 2026  
**Périmètre :** plateforme Splunk du lab Builder  
**Statut :** finalisé à partir des contrôles réellement mis en place à l’étape globale 11

---

## 1. Objectif

La stratégie de supervision doit permettre de détecter rapidement :

- une indisponibilité de Splunk ;
- la disparition d’un Universal Forwarder ;
- une interruption totale ou partielle de l’ingestion ;
- une dégradation de la fraîcheur des données ;
- une augmentation du délai d’indexation ;
- une saturation du pipeline Splunk ;
- une dégradation du scheduler et des recherches planifiées.

Le principe retenu est de superviser **toute la chaîne**, et pas uniquement le statut du service `splunkd`.

```text
Infrastructure
    ↓
Splunk
    ↓
Universal Forwarder
    ↓
Transport
    ↓
Ingestion
    ↓
Qualité / fraîcheur
    ↓
Scheduler
    ↓
Alertes / détections
```

---

# 2. Architecture supervisée

```text
DC01 (10.0.0.5)
│
│ Windows Security
│ Sysmon
│ PowerShell Operational
│
▼
Splunk Universal Forwarder
│
│ TCP/9997
▼
SPLUNK01 (10.0.0.20)
│
├── Splunk Enterprise 10.4.1
├── index=windows
├── _internal
├── _introspection
├── Monitoring Console
├── Forwarder Monitoring
├── Platform Alerts
└── Builder - Splunk Platform Health
```

---

# 3. Axe 1 — Disponibilité de SPLUNK01

## Indicateurs

- état du processus Splunk ;
- état du service systemd ;
- espace disque ;
- mémoire disponible ;
- pression générale sur la VM.

## Contrôles

```bash
sudo -u splunk /opt/splunk/bin/splunk status
systemctl status Splunkd --no-pager
df -h /
free -h
```

## Sources complémentaires

```text
/opt/splunk/var/log/splunk/splunkd.log
_internal
_introspection
Monitoring Console
```

## Objectif

Distinguer rapidement :

```text
problème Splunk
        ≠
problème système Linux
```

---

# 4. Axe 2 — Santé des Universal Forwarders

## Objectif

Détecter un collecteur qui ne communique plus avec Splunk.

## Moyens

- Monitoring Console ;
- Forwarder Monitoring ;
- connexions internes Splunk ;
- Platform Alert `Missing forwarders`.

## Principe

```text
UF actif
    ≠
garantie que les données arrivent
```

La présence du forwarder est donc contrôlée séparément de la fraîcheur de l’ingestion.

---

# 5. Axe 3 — Fraîcheur des données

## Objectif

Identifier rapidement une source devenue silencieuse.

Une interruption peut être :

```text
totale
→ toutes les données DC01 disparaissent

partielle
→ Security disparaît mais Sysmon continue
```

## Contrôle type

```spl
index=windows earliest=-24h
| stats count latest(_time) AS lastEvent by source
| eval age_seconds=now()-lastEvent
| convert ctime(lastEvent)
| sort - age_seconds
```

## Alerte mise en place

```text
LAB - Windows ingestion stale
```

Configuration :

```text
condition     absence de données récentes > 10 minutes
schedule      */5 * * * *
trigger       Results > 0
severity      High
mode          Trigger once
```

---

# 6. Axe 4 — Délai d’indexation

## Objectif

Détecter une situation dans laquelle les données arrivent encore mais trop tard.

## Mesure

```spl
index=windows earliest=-60m
| eval delay_sec=_indextime-_time
| stats
    avg(delay_sec) AS avg_delay
    max(delay_sec) AS max_delay
    perc95(delay_sec) AS p95_delay
  by source
```

## Intérêt

Distinguer :

```text
absence de donnée
        ≠
donnée présente mais retardée
```

Les valeurs observées dans le lab servent de baseline locale, pas de SLA de production.

---

# 7. Axe 5 — Santé du pipeline d’ingestion

## Sources

```text
_internal
metrics.log
splunkd.log
Monitoring Console
```

## Indicateur important

Queues bloquées ou saturées.

## Alerte activée

```text
Saturated Event-Processing Queues
```

## Contrôle type

```spl
index=_internal source=*metrics.log*
group=queue blocked=true earliest=-60m
| stats count latest(_time) AS lastBlocked by host name
```

## Principe

Une queue saturée constitue un **symptôme de pipeline**.  
Elle ne doit pas être traitée automatiquement comme la cause racine.

---

# 8. Axe 6 — Santé du scheduler

## Objectif

Vérifier que les recherches planifiées et alertes sont réellement exécutées.

Une plateforme peut être disponible et continuer à ingérer tout en ayant des détections non exécutées.

## Observation du lab

Dans Scheduler Activity :

```text
2/2 CPU
16 unique scheduled reports
Skip Ratio ≈ 44,88 %
929 recherches status=skipped dans l’historique observé
```

Cette observation est conservée comme signal de capacité / performance à investiguer ultérieurement.

Elle n’est pas présentée comme une cause racine déjà démontrée.

## Risque

```text
ingestion OK
+ données OK
+ recherche planifiée skipped
=
fenêtre potentielle de non-détection
```

---

# 9. Axe 7 — Supervision visuelle

Dashboard créé :

```text
Builder - Splunk Platform Health
```

## Panels

1. fraîcheur des sources Windows ;
2. forwarders connectés ;
3. erreurs Splunk ;
4. queues bloquées ;
5. débit de `index=windows` ;
6. délai d’indexation.

Le dashboard donne une vue de premier niveau.  
Le diagnostic détaillé s’effectue ensuite avec `_internal`, `metrics.log`, `splunkd.log`, `btool` et les recherches ciblées.

---

# 10. Alertes de plateforme

Alertes activées ou créées :

```text
Missing forwarders
Saturated Event-Processing Queues
LAB - Windows ingestion stale
```

Elles couvrent trois types de rupture différents :

```text
collecteur absent
pipeline dégradé
donnée silencieuse
```

---

# 11. Matrice de supervision

| Couche | Risque recherché | Contrôle principal | Preuve dans le lab |
|---|---|---|---|
| Infrastructure | CPU/RAM/disque/service | CLI + Monitoring Console | Oui |
| Splunk | erreurs internes | `splunkd.log`, `_internal` | Oui |
| Forwarder | UF disparu | Forwarder Monitoring | Oui |
| Transport | rupture UF → Splunk | connexions / port 9997 | Oui |
| Ingestion | absence de données | fraîcheur `index=windows` | Oui |
| Performance | retard / queues | `_indextime`, `metrics.log` | Oui |
| Scheduler | recherches skipped | Scheduler Activity | Oui |
| Alerting | absence de signal | Platform Alerts / saved searches | Oui |

---

# 12. Niveaux de réaction

## Critique

Exemples :

```text
Splunk indisponible
ingestion totalement interrompue
disque empêchant l’indexation
```

Action :

> diagnostic immédiat et remise en service après collecte des éléments utiles.

## Élevé

Exemples :

```text
source Windows stale
forwarder disparu
queue durablement saturée
```

Action :

> qualification rapide du périmètre et recherche de la cause racine.

## À surveiller

Exemples :

```text
hausse ponctuelle du délai
WARN isolé
scheduler dégradé sur VM de lab
```

Action :

> corréler, mesurer et ne corriger qu’après qualification.

---

# 13. Méthode d’escalade

Lorsqu’un problème est détecté :

```text
1. qualifier le symptôme
2. relever l’heure et le périmètre
3. vérifier la disponibilité
4. vérifier le forwarder / transport
5. vérifier la fraîcheur
6. vérifier les queues / performances
7. vérifier la configuration effective
8. identifier la cause
9. corriger
10. valider de bout en bout
11. documenter
```

Le détail opérationnel est porté par :

```text
13.2 — Runbook d’exploitation et de diagnostic
```

---

# 14. Limites du lab

La stratégie a été construite sur une plateforme standalone et une VM à ressources limitées.

Elle ne valide pas :

- la haute disponibilité ;
- le clustering d’indexers ;
- le Search Head Clustering ;
- le multisite ;
- le dimensionnement production ;
- les SLA d’une plateforme industrielle.

Elle valide en revanche la capacité à raisonner sur :

```text
disponibilité
collecte
transport
ingestion
qualité
performance
scheduler
alerting
diagnostic
```

---

# 15. Critère de réussite

La plateforme est considérée correctement supervisée si une rupture significative peut être :

```text
détectée
→ localisée
→ qualifiée
→ investiguée
→ corrigée
→ validée
```

sans dépendre uniquement d’un constat manuel d’un analyste.

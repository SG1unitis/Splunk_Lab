# Runbook d’exploitation et de diagnostic — Lab Splunk Builder

**Version :** 1.0  
**Statut :** V1 opérationnelle — à éprouver et enrichir après reprise de l’étape 12 « pannes volontaires + diagnostic »  
**Périmètre :** Lab Splunk Builder / supervision, collecte Windows, ingestion, recherches planifiées et santé plateforme

---

## 1. Objectif

Ce runbook fournit une méthode reproductible pour diagnostiquer une dégradation de la plateforme Splunk du lab sans modifier la configuration au hasard.

La logique générale est :

**symptôme → périmètre → couche en défaut → preuve → cause → correction → validation**

Le runbook couvre principalement :

- indisponibilité de Splunk ;
- Universal Forwarder absent ou non communicant ;
- interruption totale ou partielle de l’ingestion Windows ;
- retard d’indexation ;
- saturation des queues ;
- recherches planifiées ignorées ou en retard ;
- erreur de configuration / précédence Splunk ;
- validation après correction.

---

## 2. Architecture de référence

### SPLUNK01

- **IP :** `10.0.0.20`
- **Rôle :** Splunk Enterprise
- **Port de réception UF :** `9997/TCP`
- **Port de management :** `8089/TCP`
- **Monitoring Console :** configurée en mode standalone
- **Deployment Server :** utilisé pour administrer les configurations du forwarder

### DC01

- **Rôle :** Windows Server / source de données
- **Collecteur :** Splunk Universal Forwarder
- **Principales données supervisées :**
  - Windows Security ;
  - Sysmon ;
  - PowerShell.
- **Index principal :** `windows`

### Déploiement centralisé

```text
SC_Windows_DC
└── DC01
    ├── TA_builder_windows
    └── TA_builder_outputs
```

### Supervision déjà mise en place

- Forwarder Monitoring ;
- Monitoring Console ;
- `_internal` ;
- `_introspection` ;
- Platform Alert **Missing forwarders** ;
- Platform Alert **Saturated Event-Processing Queues** ;
- alerte **LAB - Windows ingestion stale** ;
- dashboard **Builder - Splunk Platform Health**.

---

# 3. Règles de diagnostic

## Règle 1 — Ne pas redémarrer immédiatement

Un redémarrage peut masquer la cause et supprimer des éléments utiles au diagnostic.

Avant toute action corrective, relever si possible :

- heure du symptôme ;
- host concerné ;
- source/sourcetype concerné ;
- dernier événement reçu ;
- état du forwarder ;
- erreurs Splunk ;
- état des queues ;
- configuration effective via `btool`.

## Règle 2 — Distinguer disponibilité et ingestion

Ces situations ne sont pas équivalentes :

```text
UF arrêté
UF actif mais réseau coupé
UF connecté mais une input ne collecte plus
Splunk reçoit mais indexe avec retard
Splunk indexe correctement mais une recherche planifiée est skipped
```

## Règle 3 — Utiliser la configuration effective

Ne pas conclure qu’un fichier `.conf` est correct uniquement parce que son contenu semble correct.

Utiliser :

```text
btool <conf> list --debug
```

pour connaître la valeur réellement appliquée et son fichier d’origine.

---

# 4. Arbre de décision rapide

```text
SYMPTÔME
   |
   +-- Splunk Web / plateforme indisponible
   |      |
   |      +--> vérifier splunkd / systemd / CPU-RAM-disque / splunkd.log
   |
   +-- Plus de données Windows
   |      |
   |      +--> fraîcheur des données
   |             |
   |             +-- toutes les sources absentes
   |             |      --> UF / réseau / outputs / receiver
   |             |
   |             +-- une seule source absente
   |                    --> inputs / source Windows / configuration
   |
   +-- Données présentes mais en retard
   |      |
   |      +--> _time vs _indextime / queues / ressources
   |
   +-- Alertes ou recherches non exécutées
          |
          +--> Scheduler Activity / scheduler.log / charge plateforme
```

---

# 5. Contrôle initial standard

Avant de chercher une cause spécifique, effectuer un contrôle global rapide.

## 5.1 SPLUNK01

```bash
sudo -u splunk /opt/splunk/bin/splunk status
systemctl status Splunkd --no-pager
df -h /
free -h
```

Puis :

```bash
sudo tail -n 100 /opt/splunk/var/log/splunk/splunkd.log
```

### Interprétation

- `splunkd` arrêté → priorité à la plateforme elle-même ;
- disque plein → risque direct pour l’indexation ;
- RAM/CPU fortement contraints → possible dégradation générale ;
- `ERROR` / `FATAL` dans `splunkd.log` → investigation ciblée ;
- `WARN` seul → ne pas conclure à une panne sans corrélation avec le symptôme.

---

# 6. Incident A — Plus aucun log Windows récent

## Symptôme

- alerte `LAB - Windows ingestion stale` ;
- dashboard indiquant une fraîcheur anormale ;
- aucune donnée récente dans `index=windows`.

## Étape 1 — Confirmer le symptôme

```spl
index=windows earliest=-24h
| stats count latest(_time) AS lastEvent by source
| eval age_seconds=now()-lastEvent
| convert ctime(lastEvent)
| sort - age_seconds
```

### Décision

Si **toutes** les sources Windows vieillissent en même temps, suspecter en priorité :

1. Universal Forwarder ;
2. connectivité vers `10.0.0.20:9997` ;
3. configuration `outputs.conf` ;
4. receiver Splunk.

Si une seule source est absente, passer à **Incident C — ingestion partielle**.

## Étape 2 — Vérifier le forwarder sur DC01

```powershell
Get-Service SplunkForwarder
```

Puis :

```powershell
Test-NetConnection 10.0.0.20 -Port 9997
```

### Lecture

- service arrêté → panne locale UF ;
- service actif + port 9997 inaccessible → réseau/firewall/receiver ;
- service actif + port accessible → poursuivre vers logs et configuration.

## Étape 3 — Vérifier les logs UF

Dans le journal `splunkd.log` du forwarder, rechercher notamment :

```powershell
Get-Content "$UF_HOME\var\log\splunk\splunkd.log" -Tail 500 |
Select-String "TcpOutputProc|ERROR|WARN"
```

`$UF_HOME` doit être défini avant utilisation avec le chemin réel d’installation du Universal Forwarder sur DC01. Exemple de principe : `$UF_HOME = '<chemin réel du Universal Forwarder>'`. Le chemin exact n’est pas figé ici car il n’a pas été consigné dans l’état de reprise.

## Étape 4 — Vérifier la configuration effective

```powershell
& "$UF_HOME\bin\splunk.exe" btool outputs list --debug
```

Contrôler notamment que la destination effective correspond bien à :

```text
10.0.0.20:9997
```

## Étape 5 — Contrôler côté Splunk

```spl
index=_internal source=*metrics.log* group=tcpin_connections
| dedup hostname
| table _time hostname version sourceIp destPort ssl
```

Objectif : vérifier que DC01 est vu comme connexion entrante active.

## Validation après correction

Ne pas se contenter du retour du service.

Valider successivement :

1. UF actif ;
2. `9997/TCP` joignable ;
3. connexion visible côté Splunk ;
4. nouveaux événements dans `index=windows` ;
5. fraîcheur redevenue normale ;
6. alerte stale non déclenchée au cycle suivant.

---

# 7. Incident B — Forwarder manquant

## Symptôme

Platform Alert :

**Missing forwarders**

ou disparition de DC01 dans Forwarder Monitoring.

## Contrôles

Sur DC01 :

```powershell
Get-Service SplunkForwarder
Test-NetConnection 10.0.0.20 -Port 9997
```

Puis :

```powershell
& "$UF_HOME\bin\splunk.exe" btool outputs list --debug
```

Côté SPLUNK01 :

```spl
index=_internal source=*metrics.log* group=tcpin_connections
| dedup hostname
| table _time hostname version sourceIp destPort ssl
```

## Causes possibles

- UF arrêté ;
- blocage réseau ;
- mauvaise destination dans `outputs.conf` ;
- receiver non disponible ;
- configuration centralisée non appliquée comme prévu.

## Critère de résolution

DC01 doit réapparaître dans Forwarder Monitoring **et** recommencer à produire des événements récents.

---

# 8. Incident C — Une source Windows disparaît mais les autres continuent

## Exemple

```text
Sysmon        OK
PowerShell    OK
Security      STALE
```

Dans ce cas, le transport général UF → Splunk fonctionne probablement encore.

## Étape 1 — Identifier précisément la source

```spl
index=windows earliest=-24h
| stats count latest(_time) AS lastEvent by source
| eval age_seconds=now()-lastEvent
| convert ctime(lastEvent)
| sort - age_seconds
```

## Étape 2 — Vérifier `inputs.conf`

Sur DC01 :

```powershell
& "$UF_HOME\bin\splunk.exe" btool inputs list --debug
```

Vérifier :

- stanza attendue ;
- `disabled` ;
- index ;
- sourcetype ;
- fichier/app ayant fourni la valeur effective.

## Étape 3 — Vérifier la source Windows elle-même

Confirmer que Windows génère encore les événements attendus.

## Étape 4 — Vérifier le déploiement centralisé

Si l’input est gérée par `TA_builder_windows`, vérifier que la configuration reçue par DC01 correspond à celle attendue via Deployment Server / Agent Management.

## Critère de résolution

La source concernée doit recommencer à produire de nouveaux événements sans perturber les autres sources.

---

# 9. Incident D — Délai d’indexation anormal

## Symptôme

Les événements arrivent, mais tardivement.

## Recherche de référence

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

## Référence observée dans le lab

Ordres de grandeur déjà observés :

- Security : environ `320 s` de moyenne ;
- PowerShell : environ `96 s` ;
- Sysmon : environ `100 s`.

Ces valeurs sont des **observations du lab**, pas des SLA de production.

## Contrôles complémentaires

### Queues

```spl
index=_internal source=*metrics.log*
group=queue
blocked=true
earliest=-60m
| stats count latest(_time) AS lastBlocked by host name
```

### Ressources SPLUNK01

```bash
free -h
df -h /
uptime
```

## Causes à rechercher

- queues bloquées ;
- manque de ressources ;
- burst d’événements ;
- problème de parsing ;
- ralentissement général de la VM.

## Critère de résolution

Le délai doit revenir dans l’ordre de grandeur habituel du lab et les queues ne doivent plus apparaître bloquées.

---

# 10. Incident E — Saturation des queues

## Symptôme

Platform Alert :

**Saturated Event-Processing Queues**

ou événements `blocked=true`.

## Recherche

```spl
index=_internal source=*metrics.log*
group=queue
blocked=true
earliest=-60m
| stats count latest(_time) AS lastBlocked by host name
```

## Diagnostic

Corréler avec :

- CPU ;
- RAM ;
- espace disque ;
- volume d’ingestion ;
- retard d’indexation ;
- `splunkd.log` ;
- `metrics.log`.

## Principe

Une queue bloquée est un **symptôme de pipeline**, pas nécessairement la cause racine.

Ne pas augmenter arbitrairement une taille de queue sans identifier l’étape qui ralentit.

---

# 11. Incident F — Recherches planifiées skipped

## Symptôme

Dans Scheduler Activity :

- recherches ignorées (`status=skipped`) ;
- latence élevée ;
- Skip Ratio important.

## Observation réelle du lab

Une observation a montré environ :

- `2/2 CPU` ;
- `16` scheduled reports uniques ;
- Skip Ratio d’environ `44,88 %` sur une heure ;
- nombreux événements `status=skipped`.

Le lab tourne sur une VM limitée : ce constat constitue un signal de capacité, pas à lui seul la preuve d’une mauvaise configuration.

## Diagnostic

1. vérifier Scheduler Activity ;
2. relever les recherches concernées ;
3. vérifier si plusieurs recherches sont planifiées simultanément ;
4. corréler avec CPU/RAM ;
5. consulter les logs internes liés au scheduler ;
6. distinguer :
   - manque de ressources ;
   - concurrence de recherches ;
   - recherche trop coûteuse ;
   - cadence trop agressive.

## Risque SOC

Une recherche de détection skipped peut créer une **fenêtre de non-détection**, même si l’ingestion fonctionne parfaitement.

---

# 12. Incident G — Splunkd indisponible

## Symptôme

- Splunk Web inaccessible ;
- CLI signale que Splunk ne tourne pas ;
- ingestion interrompue.

## Contrôles

```bash
sudo -u splunk /opt/splunk/bin/splunk status
systemctl status Splunkd --no-pager
df -h /
free -h
sudo tail -n 100 /opt/splunk/var/log/splunk/splunkd.log
```

## Ordre de raisonnement

```text
processus Splunk
   ↓
service systemd
   ↓
ressources Linux
   ↓
logs Splunk
   ↓
configuration
```

## Correction

La correction dépend de la cause identifiée.

Le redémarrage ne doit intervenir qu’après avoir collecté les éléments nécessaires au diagnostic, sauf impératif de remise en service immédiate.

## Validation

Après remise en service :

- `splunk status` OK ;
- service `Splunkd` actif ;
- Web disponible ;
- UF reconnecté ;
- ingestion récente ;
- absence d’erreur critique nouvelle.

---

# 13. Incident H — Mauvaise configuration / précédence

## Symptôme

Le fichier modifié semble correct mais Splunk applique un comportement différent.

## Outil principal : btool

### Inputs

```powershell
& "$UF_HOME\bin\splunk.exe" btool inputs list --debug
```

### Outputs

```powershell
& "$UF_HOME\bin\splunk.exe" btool outputs list --debug
```

### Deployment client

```powershell
& "$UF_HOME\bin\splunk.exe" btool deploymentclient list --debug
```

Sur Splunk Enterprise, appliquer la même logique avec :

```bash
sudo -u splunk /opt/splunk/bin/splunk btool <conf> list --debug
```

## Ce que l’on cherche

- valeur effective ;
- stanza effective ;
- app ou répertoire qui fournit la valeur ;
- conflit `default/` vs `local/` ;
- doublon entre apps ;
- ancienne configuration toujours prioritaire.

## Principe

```text
fichier que je regarde
        ≠
configuration réellement appliquée
```

`btool --debug` sert à faire le lien entre les deux.

---

# 14. Validation standard après toute correction

Une correction n’est considérée comme terminée qu’après validation de bout en bout.

## Checklist

- [ ] Le service concerné est actif.
- [ ] La connectivité attendue est rétablie.
- [ ] La configuration effective est correcte.
- [ ] Les logs ne montrent plus l’erreur associée.
- [ ] Le forwarder est visible si concerné.
- [ ] De nouveaux événements sont indexés.
- [ ] La fraîcheur des sources redevient normale.
- [ ] Le délai d’indexation est cohérent.
- [ ] Les queues ne sont pas bloquées.
- [ ] Les alertes/recherches planifiées fonctionnent si elles étaient impactées.
- [ ] L’heure de résolution et la cause racine sont consignées.

---

# 15. Informations à conserver pour un ticket ou une escalade

Pour chaque incident :

```text
Date / heure :
Symptôme initial :
Périmètre :
Host(s) :
Source(s) / sourcetype(s) :
Index :
Dernier événement reçu :
État UF :
Connectivité 9997 :
État splunkd :
Messages ERROR/WARN pertinents :
Résultat btool :
État des queues :
État scheduler :
Cause racine :
Action corrective :
Validation :
Durée d’incident :
```

Ne conserver que les éléments pertinents ; l’objectif est de permettre à une autre personne de reprendre le diagnostic sans recommencer depuis zéro.

---

# 16. Sources techniques internes utiles

## `_internal`

Utilisé notamment pour :

- `splunkd.log` ;
- `metrics.log` ;
- connexions forwarders ;
- queues ;
- scheduler.

## `_introspection`

Utilisé pour observer les ressources et l’instrumentation Splunk.

## Monitoring Console

Utilisée pour :

- santé plateforme ;
- ressources ;
- Forwarder Monitoring ;
- indexes / volumes ;
- Scheduler Activity ;
- Platform Alerts.

## Dashboard Builder

**Builder - Splunk Platform Health**

Panels mis en place :

1. fraîcheur des sources Windows ;
2. forwarders connectés ;
3. erreurs Splunk ;
4. queues bloquées ;
5. débit de `index=windows` ;
6. délai d’indexation.

---

# 17. Limites actuelles de cette V1

L’étape globale 12 « pannes volontaires + diagnostic » est volontairement mise en pause.

Par conséquent :

- les contrôles décrits dans ce runbook reposent sur des composants réellement configurés et observés dans le lab ;
- les scénarios d’injection de panne ne doivent pas encore être présentés comme tous testés de bout en bout ;
- après reprise de l’étape 12, chaque scénario réellement exécuté devra être ajouté avec :
  - panne injectée ;
  - symptômes observés ;
  - commandes/recherches utilisées ;
  - cause trouvée ;
  - correction ;
  - temps de diagnostic ;
  - preuve de retour à la normale.

Ce document deviendra alors la version finale du runbook Builder.

---

# 18. Méthode à retenir

```text
1. Qualifier le symptôme
2. Déterminer le périmètre
3. Vérifier la plateforme
4. Vérifier le transport
5. Vérifier la configuration effective
6. Vérifier l’ingestion
7. Vérifier les performances
8. Vérifier les recherches planifiées
9. Identifier la cause
10. Corriger
11. Valider de bout en bout
12. Documenter
```

Le point central du runbook est de **ne jamais confondre le symptôme avec la cause racine**.

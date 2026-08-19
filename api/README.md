# Splunk REST API — exemples utilisés dans le lab

Port de management / API :

```text
8089/TCP
```

## Vérifier l’instance

```bash
curl -sS -k -u splunk \
  "https://localhost:8089/services/server/info?output_mode=json"
```

## Créer un Search Job

```bash
curl -sS -k -u splunk \
  https://localhost:8089/services/search/jobs \
  -d 'search=search index=windows | stats count by sourcetype' \
  -d 'earliest_time=-24h' \
  -d 'latest_time=now' \
  -d 'output_mode=json'
```

La réponse contient un `SID`.

## Lire l’état du job

```bash
curl -sS -k -u splunk \
  "https://localhost:8089/services/search/jobs/$SID?output_mode=json"
```

Attendre :

```text
isDone = 1
```

## Lire les résultats

```bash
curl -sS -k -u splunk \
  "https://localhost:8089/services/search/jobs/$SID/results?output_mode=json&count=0"
```

## Lire les fired alerts

```bash
curl -sS -k -u splunk \
  "https://localhost:8089/servicesNS/-/search/alerts/fired_alerts/-?output_mode=json&count=0"
```

## Sécurité

Dans ce lab, `-k` / `verify=False` ont été utilisés avec un certificat auto-signé local.

Ce n’est pas une recommandation de production. En production :

- valider le certificat TLS ;
- utiliser un compte de service à privilèges minimaux ;
- sortir les secrets du code ;
- filtrer strictement l’accès au port `8089`.

# Evidence — preuves du Lab Splunk Builder

Les captures de ce dossier proviennent du lab réel.

## Preuves principales

1. `01-ingestion-windows-multisources.png` — ingestion récente de Security, Sysmon et PowerShell dans `index=windows`.
2. `02-cim-endpoint-processes-tstats.png` — exploitation du Data Model CIM `Endpoint.Processes` via `tstats`.
3. `03-btool-effective-outputs.png` — configuration effective issue de `TA_builder_outputs/local/outputs.conf`, destination `10.0.0.20:9997`.
4. `04-deployment-server-sc-windows-dc.png` — Server Class `SC_Windows_DC`, ciblage `DC01`, apps `TA_builder_outputs` et `TA_builder_windows`.
5. `05-det001-trigger-history.png` — alerte `PowerShell Encoded Command` activée, planifiée et réellement déclenchée.
6. `06-platform-health-dashboard.png` — dashboard de supervision : fraîcheur, forwarder, erreurs, queue et débit.

## Preuves secondaires

- `secondary-monitoring-console-health.png` — Monitoring Console, anomalies ressources / scheduler.
- `secondary-det001-alert-enabled.png` — configuration de l’alerte DET-001.

## Remarque

Le dashboard montre volontairement des états `WARN` / `STALE` ainsi qu’une `parsingqueue` bloquée à l’instant de la capture. C’est une preuve utile : la supervision rend visibles les dégradations réelles du lab et ne se limite pas à afficher un état nominal.

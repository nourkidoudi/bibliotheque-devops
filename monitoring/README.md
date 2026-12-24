# Supervision

Prometheus collecte les métriques, Grafana les affiche.

## Prérequis
Cluster Kubernetes avec `kube-prometheus-stack`.

## Alertes
    kubectl apply -f monitoring/alerts.yaml

| Alerte | Condition | Gravité |
|---|---|---|
| ApplicationIndisponible | 0 réplica disponible pendant 2 min | critical |
| RedemarragesFrequents | plus de 3 redémarrages en 15 min | warning |
| MemoireElevee | plus de 90 % de la limite pendant 5 min | warning |

## Dashboards
Grafana > Dashboards > New > Import, puis charger les fichiers de `dashboards/`.
Choisir ensuite le namespace de l'application.

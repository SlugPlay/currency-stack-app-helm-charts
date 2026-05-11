# Домашнее задание №8 - Helm Chart

Helm chart для деплоя приложения `currency-app-min` в Kubernetes кластер.
Поддерживает окружения `production`, `staging` и `default`.

---

## Структура репозитория

```
app-helm-charts/
├── Chart.yaml
├── values.yaml              # дефолтные значения
├── values-production.yaml   # переопределения для production
├── values-staging.yaml      # переопределения для staging
└── templates/
    ├── namespace.yaml        # Namespace
    ├── deployment.yaml       # Deployment
    ├── service.yaml          # Service
    ├── httproute.yaml        # HTTPRoute (GatewayAPI)
    ├── hpa.yaml              # HorizontalPodAutoscaler
    ├── pdb.yaml              # PodDisruptionBudget
    └── tests/
        └── test-connection.yaml
```

---

## Основные параметры конфигурации

| Параметр | Описание | Default |
|---|---|---|
| `appName` | Имя приложения | `currency-app` |
| `environment` | Окружение (`production`, `staging`, `default`) | `default` |
| `namespace` | Namespace в кластере | `currency-app-default` |
| `appPort` | Порт на которое ссылаются все ресурсы | `8000` |
| `appLabel` | Label, который будет на всех созданных ресурсах этого чарта | `currency` |

## Окружения

### default (локальная разработка)

```bash
helm install currency-app .
```

- Hostname: `localhost`
- Реплики: `1`
- Resources: минимальные

### staging

```bash
helm install currency-app . -f values-staging.yaml
```

- Namespace: `currency-app-staging`
- Hostname: `staging.slugplay.space`
- Image tag: SHA коммита (обновляется Jenkins при пуше в `main`)
- Реплики: `3`

### production

```bash
helm install currency-app . -f values-production.yaml
```

- Namespace: `currency-app-production`
- Hostname: `slugplay.space`
- Image tag: semver тег (обновляется Jenkins при создании тега `v*`)
- Реплики: `3`
- RollingUpdate стратегия

---

## Деплой через ArgoCD

Chart управляется через ArgoCD — ручной деплой не требуется.
Jenkins автоматически обновляет `image.tag` в `values-staging.yaml` или `values-production.yaml`,
ArgoCD подхватывает изменения и синхронизирует кластер.

```
Jenkins push image.tag → app-helm-charts → ArgoCD sync → кластер
```

ArgoCD Applications находятся в репозитории `infra`:
```
infra/manifests/argocd/applications/
├── currency-production.yaml
└── currency-staging.yaml
```
Подробнее об ArgoCD можно узнать тут: [infra/argocd/README.md](https://education-git.yadro.com/education/devops/2026/m.nasonov/currency-stack/infra/-/blob/m.nasonov/deploy-to-k8s/argocd/README.md)
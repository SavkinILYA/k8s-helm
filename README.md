# Домашнее задание к занятию «Helm» Савкин ИН

---

## Задание 1. Подготовить Helm-чарт для приложения

### Структура чарта

```
myapp/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    └── service.yaml
```

### Chart.yaml

```yaml
apiVersion: v2
name: myapp
description: A Helm chart for Kubernetes
type: application
version: 0.1.0
appVersion: "1.16.0"
```

### values.yaml

```yaml
nginx:
  image: nginx
  tag: "1.25"
  replicas: 1

multitool:
  image: wbitt/network-multitool
  tag: "latest"
  replicas: 1
```

### templates/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-nginx
  namespace: {{ .Release.Namespace }}
spec:
  replicas: {{ .Values.nginx.replicas }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-nginx
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-nginx
    spec:
      containers:
      - name: nginx
        image: {{ .Values.nginx.image }}:{{ .Values.nginx.tag }}
        ports:
        - containerPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-multitool
  namespace: {{ .Release.Namespace }}
spec:
  replicas: {{ .Values.multitool.replicas }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-multitool
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-multitool
    spec:
      containers:
      - name: multitool
        image: {{ .Values.multitool.image }}:{{ .Values.multitool.tag }}
        env:
        - name: HTTP_PORT
          value: "8080"
        ports:
        - containerPort: 8080
```

### templates/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-nginx-svc
  namespace: {{ .Release.Namespace }}
spec:
  selector:
    app: {{ .Release.Name }}-nginx
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-multitool-svc
  namespace: {{ .Release.Namespace }}
spec:
  selector:
    app: {{ .Release.Name }}-multitool
  ports:
  - port: 8080
    targetPort: 8080
```

### Проверка чарта

```bash
helm lint myapp/
helm template myapp/
```

![helm lint и template](img/1.png)

---

## Задание 2. Запустить две версии в разных неймспейсах

### Создание неймспейсов и установка релизов

```bash
kubectl create namespace app1
kubectl create namespace app2

# Версия 1 в app1 — nginx 1.25
helm install myapp-v1 myapp/ -n app1 --set nginx.tag=1.25

# Версия 2 в app1 — nginx 1.26
helm install myapp-v2 myapp/ -n app1 --set nginx.tag=1.26

# Версия 3 в app2 — nginx 1.27
helm install myapp-v3 myapp/ -n app2 --set nginx.tag=1.27
```

### Результат

```bash
helm list -A
kubectl get pods -n app1
kubectl get pods -n app2
```

![helm list и поды](img/2.png)

Три релиза запущены:
- `myapp-v1` в namespace `app1` с nginx 1.25
- `myapp-v2` в namespace `app1` с nginx 1.26
- `myapp-v3` в namespace `app2` с nginx 1.27

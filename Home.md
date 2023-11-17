Welcome to the fastapiwebhook-green wiki!

# Green Environment

## Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: bitroid-dev
  name: fastapiwebhook-blue
  annotations: {}
spec:
  selector:
    matchLabels:
      app: fastapiwebhook-blue
  replicas: 2
  template:
    metadata:
      labels:
        app: fastapiwebhook-blue
    spec:
      containers:
        - name: container
          image: 'quay.io/hemanth22/fastapiwebhook-blue:latest'
          ports:
            - containerPort: 8080
              protocol: TCP
          env: []
      imagePullSecrets: []
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
  paused: false
```

## Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fastapiwebhook-blue
  namespace: bitroid-dev
spec:
  selector:
    app: fastapiwebhook-blue
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
```

## Routes

```yaml
kind: Route
apiVersion: route.openshift.io/v1
metadata:
  name: fastapiwebhook-blue
  namespace: bitroid-dev
  labels: {}
spec:
  to:
    kind: Service
    name: fastapiwebhook-blue
  tls: {}
  path: /
  port:
    targetPort: 8000
```
## Blue Green Deployment

```yaml
kind: Route
apiVersion: route.openshift.io/v1
metadata:
  name: fastapiwebhook
  namespace: bitroid-dev
  labels: {}
spec:
  to:
    kind: Service
    name: fastapiwebhook-blue
    weight: 0
  tls: {}
  path: /
  port:
    targetPort: 8000
  alternateBackends:
    - weight: 100
      kind: Service
      name: fastapiwebhook-green
```
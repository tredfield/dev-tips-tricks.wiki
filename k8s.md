```bash
# list all helm resources
kubectl get all -l='app.kubernetes.io/managed-by=Helm,app.kubernetes.io/instance=release-name'
```

```bash
#rolling restart
kubectl rollout restart deployments/deployment-name
```
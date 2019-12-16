# Kubernetes

## Troubleshoot

### Access bash shell of pod
```
kubectl exec -it <pod-name> [--container <container-name>] -- /bin/bash
```
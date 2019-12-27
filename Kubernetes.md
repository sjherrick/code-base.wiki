# Kubernetes

## Troubleshoot

### Access bash shell of pod
```
kubectl exec -it <pod-name> [--container <container-name>] -- /bin/bash
```

## External Secrets

### Install

```
helm install external-secrets/kubernetes-external-secrets --name kubernetes-external-secrets --set env.AWS_REGION='us-
east-1'
```
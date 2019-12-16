# Kubernetes

## Installing Extensions
### Kubernetes External Secrets

1. Install w/ Helm
```
helm install --name kubernetes-external-secrets --set env.AWS_REGION='<aws-region>' charts/kubernetes-external-secrets
```
2. Authorize updating the default namespace in Helm(Tiller) [powershell]
```
kubectl create serviceaccount --namespace kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
$jsondata = '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'| ConvertTo-Json
kubectl patch deploy --namespace kube-system tiller-deploy -p $jsondata
```

## Troubleshoot

### Access bash shell of pod
```
kubectl exec -it <pod-name> [--container <container-name>] -- /bin/bash
```
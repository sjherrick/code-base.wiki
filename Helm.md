# Helm

## Install (Powershell)

* Need to create tiller role to enable pulling helm charts
```
helm init
kubectl create serviceaccount --namespace kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
$jsondata = '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'| ConvertTo-Json
kubectl patch deploy --namespace kube-system tiller-deploy -p $jsondata
```

## Example Pull Chart

```
helm repo add external-secrets https://godaddy.github.io/kubernetes-external-secrets/
helm install external-secrets/kubernetes-external-secrets
```
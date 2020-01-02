# Kubernetes (v1.14)

## Deployments

### Edit deployment
``kubectl edit deployment.v1.apps/ned``
* Check update status:

``kubectl rollout status deployment.v1.apps/nginx-deployment``

## Pods
### Update pod image
``kubectl rolling-update POD_NAME [--container CONTAINER_NAME] --image=IMAGE:TAG``

## Troubleshoot

### Access bash shell of pod
``kubectl exec -it <pod-name> [--container <container-name>] -- /bin/bash``

## External Secrets

### Install
``helm install external-secrets/kubernetes-external-secrets --name kubernetes-external-secrets --set env.AWS_REGION='us-east-1'``
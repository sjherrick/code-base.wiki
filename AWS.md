# AWS

## EKS

### Connect to EKS


1. Download AWS-endorsed Kubectl (using powershell):
```
curl -o kubectl.exe https://amazon-eks.s3-us-west-2.amazonaws.com/1.13.8/2019-08-14/bin/windows/amd64/kubectl.exe
```
2. Download AWS CLI
```
pip install awscli
```
3. Authenticate your session by entering your access key & secret key
```
aws configure
AWS Access Key ID [None]: ########
AWS Secret Access Key [None]: #########
```
4. Create Kubeconfig
```
aws eks --region region update-kubeconfig --name cluster_name
```
5. Ensure EKS admin has added your ARN/username to cluster RBAC (using aws-iam-authenticator)
* https://docs.aws.amazon.com/eks/latest/userguide/add-user-role.html
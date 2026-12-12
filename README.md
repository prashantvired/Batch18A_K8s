# Batch18A_K8s


<svc-name>.<namespace>.svc.cluster.local
mongodb-svc.database.svc.cluster.local

mongodb://mongodb-svc.database.svc.cluster.local:27017/travelmemory

/etc/resolv.conf


```bash
kubectl apply -f be-secret.yml
kubectl rollout restart deployment/backend-deployment -n backend
kubectl port-forward -n backend svc/backend-svc 3001:3001
```
# eks

```bash
eksctl create nodegroup --cluster prashant-eks-demo --region ap-south-1 --name worker-nodes --node-ami-family AmazonLinux2023 --node-type t3.small --nodes 2 --nodes-min 1 --nodes-max 4 --managed
```
```bash
eksctl utils write-kubeconfig --cluster prashant-eks-demo --region ap-south-1
```
 OR
 ```bash
aws eks update-kubeconfig --name prashant-eks-demo --region ap-south-1
```

To Delete:
```
eksctl delete nodegroup --cluster prashant-eks-demo --name worker-nodes --region ap-south-1
```

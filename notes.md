
```bash
<svc-name>.<namespace>.svc.cluster.local
mongodb-svc.database.svc.cluster.local

mongodb://mongodb-svc.database.svc.cluster.local:27017/travelmemory

/etc/resolv.conf

kubectl apply -f be-secret.yml
kubectl rollout restart deployment/backend-deployment -n backend
kubectl port-forward -n backend svc/backend-svc 3001:3001
```

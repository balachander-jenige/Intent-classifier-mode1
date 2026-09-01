# Check running pods and their assigned EKS worker nodes
kubectl get pods -n intent-namespace -o wide

# Check assigned NodePort
kubectl get svc intent-classifier -n intent-namespace

# View live container logs
kubectl logs deployment/intent-classifier -n intent-namespace --tail=50 -f

curl -X POST http://18.138.243.237:<ASSIGNED_NODEPORT>/predict \
  -H "Content-Type: application/json" \
  -d '{"text":"I want to cancel my subscription"}'
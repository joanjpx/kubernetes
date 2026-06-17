# 1. Primero instala el Ingress Controller (solo una vez)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# 2. Espera a que arranque
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s

# 3. Aplica tu deployment
kubectl apply -f deployment.yml

# 4. Port-forward al ingress controller (no al service directamente)
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80
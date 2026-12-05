# Travelo on Kubernetes

Run a flight-booking stack on Minikube. NGINX Ingress routes `/api` to Spring Boot and `/` to a React frontend. MySQL stores application data on a persistent volume.

## Getting started

Install Git, Minikube, kubectl, and a supported container driver. Use a dedicated local cluster with sufficient resources for two replicas of each application.

```sh
git clone https://github.com/Mount1ssir/k8s-travelo.git
cd k8s-travelo
minikube start -p travelo --cpus=4 --memory=6144
minikube -p travelo addons enable ingress
minikube -p travelo image build -t travelo-backend:1.0.0 travelo_backend
minikube -p travelo image build -t travelo-frontend:1.0.0 travelo_frontend
kubectl --context=travelo create namespace travelo
kubectl --context=travelo apply -f k8s/
# Bootstrap the tables in this fresh development database.
kubectl --context=travelo -n travelo set env deployment/backend SPRING_JPA_HIBERNATE_DDL_AUTO=update
kubectl --context=travelo -n travelo rollout status deployment/backend
kubectl --context=travelo -n travelo get pods,svc,ingress,pvc
```

The checked-in backend manifest uses `validate`, which expects existing tables. Once the tables exist, restore that setting with `kubectl --context=travelo -n travelo set env deployment/backend SPRING_JPA_HIBERNATE_DDL_AUTO=validate`. The namespace manifest is empty, so the explicit namespace creation above is required. If kubectl reports an empty manifest, use `kubectl --context=travelo -n travelo get all` to confirm the other resources were created.

Map `backend.exam.local` to the reachable ingress address in your local hosts file. With a directly routable Minikube driver, get that address with `minikube -p travelo ip`. Open http://backend.exam.local/api/hello to check routing, then http://backend.exam.local/ for the booking interface. Flight searches require flight data in MySQL.

# Kubernetes Lab — nginx su minikube

Primo esercizio pratico di Kubernetes, svolto su un cluster minikube locale
(driver Docker, Kubernetes v1.35.1).

## Cosa ho costruito

- **Deployment** `nginx-lab`: 2 repliche di nginx 1.30.8, con rollout
  verificato al cambio del template del pod.
- **Service** NodePort: esposizione sulla porta 31739 del nodo.
- **ConfigMap** `nginx-index`: pagina HTML personalizzata montata come
  volume su `/usr/share/nginx/html`. Verificato che l'aggiornamento della
  ConfigMap viene sincronizzato dal kubelet sugli stessi pod, senza
  ricrearli e senza riavviare nginx.
- **Ingress** con host `nginx.lab` e Ingress Controller ingress-nginx:
  routing HTTP per host verso il Service, sulla porta 80 standard.

## Concetti praticati

- Pod, ReplicaSet e Deployment: stato desiderato contro stato attuale,
  scaling, ricreazione automatica dei pod, rollout al cambio template.
- Service ClusterIP / NodePort e differenza con l'Ingress.
- ConfigMap come volume: separazione tra configurazione e immagine,
  sincronizzazione automatica da parte del kubelet.
- Ingress e Ingress Controller: la risorsa dichiara la regola, il
  controller la implementa.
- Diagnosi di problemi reali: proxy aziendale, pull delle immagini
  dentro il nodo minikube, errori x509 e ImagePullBackOff.

## Come riprodurlo

```bash
minikube start --driver=docker --memory=4096 --cpus=2 --kubernetes-version=v1.35.1
minikube addons enable ingress
kubectl apply -f nginx-configmap.yaml
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
kubectl apply -f nginx-ingress.yaml
kubectl get pods,svc,ingress
curl -H "Host: nginx.lab" http://$(minikube ip)/
```

## Prossimi passi

- Namespace e ResourceQuota
- Secret e variabili d'ambiente
- Liveness e readiness probe
- Helm chart per lo stesso stack

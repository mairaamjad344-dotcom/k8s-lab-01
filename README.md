\# Kubernetes + GitHub Lab



\- \*\*Name:\*\* Maira

\- \*\*Roll Number:\*\* 6S01

\- \*\*GitHub Username:\*\* mairaamjad344-dotcom



\## Commands to Run the Project



```bash

docker build -t myweb:1.0 .

kind create cluster --name lab01

kind load docker-image myweb:1.0 --name lab01

kubectl apply -f k8s/

kubectl get nodes

kubectl get pods

kubectl port-forward service/web01 8083:80


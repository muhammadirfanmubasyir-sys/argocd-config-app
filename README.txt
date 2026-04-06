$ minikube ssh -- df -h
Filesystem      Size  Used Avail Use% Mounted on
overlay        1007G   30G  927G   4% /
tmpfs            64M     0   64M   0% /dev
shm              64M   84K   64M   1% /dev/shm
tmpfs           3.9G   11M  3.8G   1% /run
tmpfs           3.9G  8.0K  3.9G   1% /tmp
/dev/sdd       1007G   30G  927G   4% /var
none            3.9G     0  3.9G   0% /usr/lib/modules/6.6.87.2-microsoft-standard-WSL2
tmpfs           5.0M     0  5.0M   0% /run/lock

1. Install Argo CD¶
===================
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

$ kubectl get pod -n argocd
NAME                                               READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                    1/1     Running   0          6m31s
argocd-applicationset-controller-f869b9f85-l6nkg   1/1     Running   0          6m32s
argocd-dex-server-656bfff4b5-ksbg7                 1/1     Running   0          6m32s
argocd-notifications-controller-9669744c8-42p2q    1/1     Running   0          6m32s
argocd-redis-7c7678cd79-p6nph                      1/1     Running   0          6m31s
argocd-repo-server-779879c89d-n2zw2                1/1     Running   0          6m31s
argocd-server-6995588757-fpkvr                     1/1     Running   0          6m31s

$ kubectl get svc -n argocd
NAME                                      TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
argocd-applicationset-controller          ClusterIP   10.106.41.52     <none>        7000/TCP,8080/TCP            8m6s
argocd-dex-server                         ClusterIP   10.106.194.120   <none>        5556/TCP,5557/TCP,5558/TCP   8m6s
argocd-metrics                            ClusterIP   10.100.29.101    <none>        8082/TCP                     8m6s
argocd-notifications-controller-metrics   ClusterIP   10.101.152.236   <none>        9001/TCP                     8m6s
argocd-redis                              ClusterIP   10.109.90.11     <none>        6379/TCP                     8m6s
argocd-repo-server                        ClusterIP   10.101.155.44    <none>        8081/TCP,8084/TCP            8m6s
argocd-server                             ClusterIP   10.97.246.140    <none>        80/TCP,443/TCP               8m6s
argocd-server-metrics                     ClusterIP   10.108.71.0      <none>        8083/TCP                     8m6s

$ kubectl get secret argocd-initial-admin-secret -n argocd -o yaml
apiVersion: v1
data:
  password: ZFljQ2w4N2hzWVZaMk0tOQ==
kind: Secret
metadata:
  creationTimestamp: "2026-04-06T03:44:15Z"
  name: argocd-initial-admin-secret
  namespace: argocd
  resourceVersion: "7797"
  uid: 06b3e679-74a9-4956-8803-0640281b4dbc
type: Opaque

$ echo ZFljQ2w4N2hzWVZaMk0tOQ== | base64 --decode
dYcCl87hsYVZ2M-9

ARGOCD USER/PWD: admin/dYcCl87hsYVZ2M-9

$ kubectl port-forward svc/argocd-server -n argocd 8888:443 --address=0.0.0.0
Forwarding from 0.0.0.0:8888 -> 8080


$ kubectl delete -f dev/deployment.yaml -n nginx
deployment.apps "nginx-deployment" deleted from nginx namespace

$ kubectl delete -f dev/service.yaml -n nginx
service "nginx-service" deleted from nginx namespace

$ kubectl delete ns nginx
namespace "nginx" deleted

$ kubectl apply -f application.yaml (ONLY ONCE!)

$ kubectl get pod -n argocd-nginx-demo
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-59f86b59ff-cffgx   1/1     Running   0          4m20s

$ kubectl get svc -n argocd-nginx-demo
NAME            TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
nginx-service   LoadBalancer   10.96.255.72   <pending>     80:32267/TCP   4m24s

$ kubectl port-forward svc/nginx-service -n argocd-nginx-demo 8080:80 --address=0.0.0.0
Forwarding from 0.0.0.0:8080 -> 80
Handling connection for 8080
Handling connection for 8080
Handling connection for 8080
Handling connection for 8080
Handling connection for 8080
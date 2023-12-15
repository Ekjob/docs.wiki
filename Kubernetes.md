# Login

## Kubeconfig

### Set env variable
export KUBECONFIG=/etc/kubernetes/admin.conf


# Imperative

## list pods

kubectl get pods (--namespace=prod / --all-namespaces) 

## Create an NGINX Pod

kubectl run nginx --image=nginx

## Generate POD Manifest YAML file (-o yaml). Don't create it(--dry-run)

kubectl run nginx --image=nginx --dry-run=client -o yaml

## Create a deployment

kubectl create deployment --image=nginx nginx

## Generate Deployment YAML file (-o yaml). Don't create it(--dry-run)

kubectl create deployment --image=nginx nginx --dry-run=client -o yaml

## Generate Deployment YAML file (-o yaml). Don’t create it(–dry-run) and save it to a file.

kubectl create deployment --image=nginx nginx --dry-run=client -o yaml > nginx-deployment.yaml

Make necessary changes to the file (for example, adding more replicas) and then create the deployment.

kubectl create -f nginx-deployment.yaml

OR

In k8s version 1.19+, we can specify the --replicas option to create a deployment with 4 replicas.

kubectl create deployment --image=nginx nginx --replicas=4 --dry-run=client -o yaml > nginx-deployment.yaml

Set default namespace

kubectl config set-context $(kubectl config current-context) --namespace=dev

Imperative Object Configuration Files
Create Objects
kubectl create -f FILENAME.yml

Update Objects
edit configuration file
kubectl replace -f FILENAME.yml

To comletely recreate the object
kubectl replace --force -f FILENAME.yml

Declarative

Create objects
kubectl apply -f FILENAME.yml
kubectl apply -f /path/to/config-files

Update objects
kubectl apply -f FILENAME.yml

Taints and tolerations
Taints - Node
kubectl taint nodes node-name key=value:taint-effect (NoSchedule | PreferNoSchedule | NoExecute )

Tolerations - PODs
(in pod-definition.yml)
apiVersion:
Kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
  - name: nginx-container
     image: nginx

  tolerations:
  - key: "app"
     operator: "Equal"
     value: "blue"
     effect: "NoSchedule"

Node selectors
Label nodes
kubectl label nodes <node-name> <label-key>=<label-value>

Node selector - PODs
(in pod-definition.yml)
apiVersion:
Kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
  - name: nginx-container
     image: nginx
  nodeSelector:
     size: Large

Node Affinity
Node Affinity - PODs
(in pod-definition.yml)
apiVersion:
Kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
  - name: nginx-container
     image: nginx
  affinity:
     nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
          - matchExpressions:
            - key: size
              operator: In (NotIn | Exists)
              values:
              - Large
              - Medium

DaemonSets
Source: https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/

Create daemonset
kubectl create -f <daemonset definition file>.yml

Get / describe daemonsets
kubectl get / describe daemonsets (daemonset name)

Schedulers
View events
kubectl get events -o wide

View scheduler logs
kubectl logs SCHEDULER --name-space=NAME_SPACE

Logging

Docker
docker run -d kodecloud/event-simulator

docker logs -f ecf

Kubernetes
kubectl logs -f POD-NAME (CONTAINER-NAME)

Rolling updates and Rollbacks
Kubectl rollout status deployment/myapp-deployment
kubectl rollout history deployment/myapp-deployment

Deployment strategy
Recreate (destroy all and build new, downtime, not default)
Rolling update (destroy and recreate one by one, no downtime, default)

Update process
1. Make a change to deployment-definition.yml
2. Run kubectl apply -f deployment-definition.yml

Or
1. kubectl set image deployment <DEPLOYMENT NAME> <CONTAINER NAME>=<CONTAINER IMAGE>:<CONTAINER VERSION>(1.9.1)
2. Update deployment-definition.yml with the info from step 1

Rollback
kubectl rollout undo deployment/myapp-deployment

Encode data with bas64

echo -n 'DATA TO ENCODE' | base64 

echo -n 'DATA TO ENCODE' | base64 --decode (to decode)

Get secrets

kubectl get secrets

kubectl describe secrets

kubectl get secret <SECRET NAME> -o yaml (show encrypted secret values)

https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/

Multi container pods

https://kubernetes.io/docs/tasks/access-application-cluster/communicate-containers-same-pod-shared-volume/

Init containers

https://kubernetes.io/docs/concepts/workloads/pods/init-containers/

UPDATES

Remove all workloads from a node:

kubectl drain <NODENAME> (cordon a node and move pods to another node)

kubectl cordon <NODENAME> (no pods can be scheduled on the node)

kubectl uncordon <NODENAME> (pods can be scheduled on the node again)

References
https://kubernetes.io/docs/concepts/overview/kubernetes-api/

Here is a link to kubernetes documentation if you want to learn more about this topic (You don't need it for the exam though):

https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md

https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api_changes.md

## Kubeadm - upgrade

kubectl drain <NODENAME>

apt-get upgrade -y kubeadm=1.12.0-00

apt-get upgrade -y kubelet=1.12.0-00

kubeadm upgrade node config --kubelet-version v1.12.0

systemctl restart kubelet

kubectl uncordon <NODENAME>

https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/

# Backup and restore methods

## Backup - resource configs

### Backup all resource configs to a file
kubectl get all -all-namespaces -o yaml > all-deploy-services.yaml

### Use backup solution
Velero (ark) by Heptio

## Backup - etcd

### backup data dir etcd.service
--data-dir=/var/lib/etcd

### Create snapshot of etcd database
ETCDCTL_API=3 etcdctl snapshot save (/path/to/store/the/file)snapshot.db

### Check the status of the snapshot
ETCDCTL_API=3 etcdctl snapshot status snapshot.db

### Restore a snapshot
service kube-apiserver stop

ETCDCTL_API=3 etcdctl snapshot restore snapshot.db --data-dir /var/lib/etcd-from-backup

systemctl daemon-reload

service etcd restart
etcd.service
  --data-dir=/var/lib/etcd-from-backup

service kube-apiserver start

![image](https://github.com/Ekjob/docs/assets/24828703/d7c9fbab-f04d-4650-ba16-5ffca36ec8b2)

## Working with ETCDCTL

etcdctl is a command line client for [etcd](https://github.com/coreos/etcd).

In all our Kubernetes Hands-on labs, the ETCD key-value database is deployed as a static pod on the master. The version used is v3.

To make use of etcdctl for tasks such as back up and restore, make sure that you set the ETCDCTL_API to 3.

You can do this by exporting the variable ETCDCTL_API prior to using the etcdctl client. This can be done as follows:

export ETCDCTL_API=3

On the Master Node:

To see all the options for a specific sub-command, make use of the -h or --help flag.

For example, if you want to take a snapshot of etcd, use:

etcdctl snapshot save -h and keep a note of the mandatory global options.

Since our ETCD database is TLS-Enabled, the following options are mandatory:

--cacert                                                verify certificates of TLS-enabled secure servers using this CA bundle

--cert                                                    identify secure client using this TLS certificate file

--endpoints=[127.0.0.1:2379]          This is the default as ETCD is running on master node and exposed on localhost 2379.

--key                                                      identify secure client using this TLS key file


Similarly use the help option for snapshot restore to see all available options for restoring the backup.

etcdctl snapshot restore -h

## References

https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#backing-up-an-etcd-cluster
https://github.com/etcd-io/website/blob/main/content/en/docs/v3.5/op-guide/recovery.md
https://www.youtube.com/watch?v=qRPNuT080Hk

# RBAC

## Create roles

![image](https://github.com/Ekjob/docs/assets/24828703/509483bc-251e-48d0-ae2a-99815e8beec5)

https://kubernetes.io/docs/reference/access-authn-authz/rbac/

### Create role
kubectl create -f developer-role.yaml

## Bind roles

![image](https://github.com/Ekjob/docs/assets/24828703/ff426123-3695-40be-bf31-5e955eea4fe3)

### Bind role
kubectl create -f devuser-developer-binding.yaml

### View roles
kubectl het roles

### View role bindings
kubectl get rolebindings

### View details of role
kubectl describe role developer

### Check access (as user)
kubectl auth can-i create deployments (--as dev-user) (--namespace test)

kubectl auth can-i delete nodes (--as dev-user) (--namespace test)

### Grant access to specific resources

![image](https://github.com/Ekjob/docs/assets/24828703/71d4e364-d85e-4d75-a35e-da433c57579d)

# Cluster roles and role bindings

![image](https://github.com/Ekjob/docs/assets/24828703/abcdb31d-ee93-4082-9714-9821f9fe8988)

![image](https://github.com/Ekjob/docs/assets/24828703/65212f9a-9a1e-4a15-8449-9c94a2cca6a4)

![image](https://github.com/Ekjob/docs/assets/24828703/975e9744-4a84-4d49-ba96-a50ab319de18)

# Network namespaces

## Create network namespace

ip netns add <NAME>

## List network namespace

ip netns

## List interfaces (host)

ip link

## List interface (namespace)

ip netns exec <NAME> ip link

or

ip link -n <NAME>

## List arp table (host)

arp

## list arp table (namespace)

ip netns exec <NAME> arp

## List routes (host)

ip route

## list routes (namespace)

ip netns exec <NAME> route

## Add virtual ethernet link

sudo ip link add veth-red type veth peer name veth-blue

## Delete virtual ethernet link

sudo ip -n red link del veth-red

## Connect virtual ethernet link to namespace

sudo ip link set veth-red netns red

## Set ip on namespace virtual ethernet adapter

sudo ip -n red addr add 192.168.15.1 dev veth-red

## Bring up virtual ethernet adapter

sudo ip -n blue link set veth-blue up

## Create Linux bridge

sudo ip link add v-net-0 type bridge

## Bring up Linux bridge

sudo ip link set dev v-net-0 up











 



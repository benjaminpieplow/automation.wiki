# Overview
## Steps Overview

1. [Provision VMs in Proxmox](https://github.com/benjaminpieplow/automation/wiki/New-K8s-Node-Cluster#provision-vms-in-proxmox)
2. [Configure VMs for Kubernetes](https://github.com/benjaminpieplow/automation/wiki/New-K8s-Node-Cluster#configure-vms-for-kubernetes)
3. [Create a cluster](https://github.com/benjaminpieplow/automation/wiki/New-K8s-Node-Cluster#create-a-cluster)
4. [Try again](https://github.com/benjaminpieplow/automation/wiki/New-K8s-Node-Cluster#screwed-up)

## Quality of Life fixes
Run,
```
inventoryDir="/home/brohner/common/inventory.yaml"
```

My root dir is `~/source/automation`; I *strongly* suggest keeping your code structured this way. If you have a different folder for your git codes, you will need to update it yourself, AFAIK this is not hard-coded in any scripts.

# Provision VMs in Proxmox
## Prerequisites
On your management machine, you will need,

* [Ansible installed](https://github.com/benjaminpieplow/automation/blob/main/bash/scripts/ansible_install.sh)
* `~/common/auth/proxmox` has valid [proxmox.yaml](https://github.com/benjaminpieplow/automation/blob/main/common/auth/proxmox.yaml)
* `~/common/inventory.yaml` has valid [inventory.yaml](https://github.com/benjaminpieplow/automation/blob/main/common/inventory.yaml) (hint: replace proxbar)


You can test this with,

```
ansible-playbook -vvvv --inventory $inventoryDir ~/source/automation/ansible/playbooks/proxmox/test_proxmox.yaml -e "proxmox_node_name=cluster_foo"
```

Where `cluster_foo` is the name of your Proxmox node in `~/common/auth/proxmox.yaml`. The output will include some JSON containing,
```
ok: [localhost] => {
    "changed": false,
    "invocation": {
        "module_args": {
            "api_host": "proxbar.bar.com",
            <other stuff>
        }
    },
    "proxmox_nodes": [
        {
            "status": "online",
            "type": "node",
            <other stuff>
        }
    ]
}
```

## Steps
### Create a template
Script: **Line by line** run [jammy-template-9000.sh](https://github.com/benjaminpieplow/automation/blob/main/bash/scripts/jammy-template-9000.sh) on a proxmox node. I will automate this *eventually*.

### Create a VM
Run the following ansible-playbook. Notes,

* You will be prompted for required info
* It takes 5+ minutes, as Ansible pushes through some restarts
* These can be run in parallel (use screen or multiple SSH windows)

```
ansible-playbook -vvvv --inventory $inventoryDir ~/source/automation/ansible/playbooks/proxmox/new-US-2204-k8s.yaml
```

-- OR -- with all variables,

```
inventoryDir="/home/brohner/common/inventory.yaml"
ansible-playbook --inventory $inventoryDir ~/source/automation/ansible/playbooks/proxmox/new-US-2204-k8s.yaml \
-e "vm_ram_max=8192 vm_ram_startup=2048 proxmox_node_name=node-foo vm_nic0_vlan=1 vm_name=vm-bar vm_id=123"
```

Where,

* `vm_ram_max` is max ballooning RAM
* `vm_ram_startup` is RAM at startup
* `vm_name` is hostname of the VM (also used in Proxmox)
* `vm_id` is the ID the VM will get in Proxmox
* `proxmox_node_name` is the name of your Proxmox node in `~/common/auth/proxmox.yaml`
* `vm_nic0_vlan` is the ID of the VLAN the VM's primary NIC will be tagged with

### Test connection to the VM
To skip mucking around with passwords, I don't set one, which means Ubuntu won't let you log into the machine. To get around this, check DHCP for IPs and SSH in using,
```
ssh root@10.0.0.1 -i ~/.kube/id_mgmt_ed25519
```


# Configure VMs for Kubernetes
This uses a Playbook to bring VMs into a ready-to-join state. It was built on the Ubuntu Jammy templates created above.

## Prerequisites
This assumes you are working from a management machine that is *not* going to be part of the cluster. It requires,

* [Ansible installed](https://github.com/benjaminpieplow/automation/blob/main/bash/scripts/ansible_install.sh)
* `~/common/inventory.yaml` has valid [inventory.yaml](https://github.com/benjaminpieplow/automation/blob/main/common/inventory.yaml) (hint: fill in k8s)
* K8s Nodes reachable via SSH

You can test this with,

```
ansible-playbook -vvvv --inventory $inventoryDir --limit k8s ~/source/automation/ansible/playbooks/test_host.yaml
```

The output will include some JSON containing,
```
PLAY RECAP **********
<host1>        : ok=2
<host2>        : ok=2
<host3>        : ok=2
```

## Steps
### Prep K8s
This either works, or your day gets long.

```
ansible-playbook --inventory $inventoryDir --limit k8s --tags "oobe" ~/source/automation/kubernetes/oobe/provision_k8s_node-cri-o.yaml
```

# Create a Cluster
A Kubernetes cluster is administered from a cluster member often called a Master Node. This step configures this node, it therefore must be done before joining nodes to the cluster.

## Prerequisites
This assumes you are working from a management machine that is *not* going to be part of the cluster. It requires,
* [kubectl installed](https://github.com/benjaminpieplow/automation/wiki/New-K8s-Node-Cluster#install-kubectl)

This also assumes a good deal of "you know what you are doing". Generic, I know; here are some lessons I learned the hard way.

* DNS can be used to address nodes in *most* scenarios; for cluster administration, making that IP static can save you a respectable amount of ouch.
* You need to know how [cluster networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/) works, why you need Calico *and* NGINX, and why you will never (want to) reach the `--pod-network-cidr` range from your routed network.

### Cluster Network
Kubernetes is kind-of built on IPv4 "for" IPv6, in that it expects generous IP ranges. It will happily eat a /16; in exchange, they're generally not expected to be routed outside the cluster (IE, the cluster handles routing). If using a SARCASM network plan, 192.168.0.0/16 can be used for this purpose.

## Steps

1. SSH to the node you want as master
```
ssh -i ~/.ssh/id_mgmt_ed25519 root@$MASTER_NODE
```
2. Create the cluster

Note: This command outputs a `kubeadm join ...` command. **SAVE THAT!** You can skip "Grab the cluster's administration/connection info" with this output.
```
kubeadm init --apiserver-advertise-address=$MASTER_NODE_IP --pod-network-cidr=192.168.0.0/16
```

Forgot to save it? Get a fresh join command with

```
kubeadm token create --print-join-command
```

## Grab the cluster's administration/connection info
Note: copy this into whatever host you use to administer the cluster. Run this from your management machine

```
mkdir -p $HOME/.kube
scp -i ~/.ssh/id_ed25519_ansible root@$MASTER_NODE_IP:/etc/kubernetes/admin.conf ~/.kube/config
#sudo chown $(id -u):$(id -g) $HOME/.kube/config
```


`kubectl` will now connect to the newly created cluster, you can test it with `kubectl get nodes` To install kubectl, see below.

## Join worker nodes to cluster
Run the `kubeadm join` command on each worker node.

## Configure cluster networking
Straight from [Install Calico](https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/onpremises#install-calico).

On your management machine, run

```
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/tigera-operator.yaml
```

Next, download a file you _think_ you will customize.
```
mkdir ~/k8s-admin
curl https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/custom-resources.yaml -O
# nano custom-resources.yaml
kubectl create -f custom-resources.yaml
```

Befor moving on to the next step, a prayer is _strongly_ suggested. A shot works too.

```
watch kubectl get pods -n calico-system
```

You should see a result similar to the below.
```
NAMESPACE     NAME                READY   STATUS                  RESTARTS         AGE
kube-system   calico-node-txngh   1/1     Running                   0              54s
```

## Configure ingress (NGINX)
So... I wanted this to be a technical guide, not a theory/course, but given how long it took me to figure it out, I'm including it here. Skip the Aside for the steps to deploy.

### Aside: Why _two_ NGINXs?
As far as I can tell, [via](https://bentoluiz.dev/self-hosting/linux/ubuntu/kubernetes/2023/06/22/selfhosting-5-loadbalancer/), there are two deployments of NGINX that make this setup highly available.

- Entrypoint/Edge _load balancer_
- Cluster _ingress controller_

The problem this has to solve is, when you (from the outside) ask for `https://example.com/foo`, your client has no idea what pod will resolve this request, it simply does an `nslookup` for `exmple.com` and chucks the request at the IP address returned by DNS. To solve that problem, a system must be aware of which pod(s) are currently available to give you `/foo`, so you don't get the pod running `/bar`. This is done by the _ingress controller_, it routes traffic delivered to the cluster around, to the pod that's currently in the mood to talk to you. The second problem you have is, how do you find that ingress service? Via DNS, duh, but even if you have your cluster nodes exposed to the internet (don't), how do you make sure you give the client an IP of a node that currently exists/functions? Hope? No, that problem is solved by a _load balancer_ which can be deployed to be highly available and serve multiple clusters/services, for example, using a dedicated hardware-accelerated F5 load balancer, or the NGINX service built into your router (because you're too poor to even get a _quote_ for an F5 BIG-IP). The _load balancer_ abstracts requests from the node answering their query, and the _ingress controller_ abstracts requests from the pod answering their query.

To make this work, the NGINX _ingress controller_ runs an instance (a pod) on each node, exposing itself on the node's IP using a "node port", a not-443 port (eg. 30535). This listens for HTTP requests destined for the cluster. The "upstream" NGINX _load balancer_ instance (F5/router) is aware of the nodes and continuously monitors their availability.

For an example, assume a 3-node cluster. Only Node3 can be reached by the load balancer, only Node2 has an App pod, and only Node1 has a functional ingress controller. Will the admin be fired? When a request comes in, it takes the following path:

- Client -> Load Balancer:443
  - Load balancer unwraps TLS
  - Load balancer determines only Node3's HTTP service is available
  - Load balancer forwards request to Node3:30535
- Load Balancer -> Node3
  - Node3's NodePort service determines the request must go to NGINX Ingress Controller
  - Node3 forwards the request to Node1's NGINX
- Node1/Ingress Controller -> APP:8443
  - Ingress controller determines request must go to App
  - Ingress controller knows only Node2 has an available App instance
  - Ingress Controller forwards request to Node2
- App processes the request, and it flows "back" to the client. The admin keeps their job.

This second communication happens over the "cluster network", that's what we need Calico for. This guide has you deploy IP-in-IP (default), but you can wrap this with encryption if moving over insecure networks, negating the need to give each App a certificate. Effectively, this networking plugin ensures that as long as a node is healthy, pods are given IP addresses reachable by the ingress controller, regardless of which node(s) either is running on. The [official documentation](https://kubernetes.github.io/ingress-nginx/deploy/baremetal/#over-a-nodeport-service) suggests using MetalLB, but also says it's in Beta, and I don't know MetalLB so... Here we are.

You can read about other NGINX solutions [here](https://kubernetes.github.io/ingress-nginx/deploy/baremetal/).

## Deploy NGINX Ingress Controller
By default, the helm chart install NGINX in a mode where it randomly selects a nodeport from a range (30000 - 32767). This does not help us, because our upstream load balancer/proxy will not run `kubectl -n ingress-nginx get svc` to figure out where it can find the service. Instead, we have to bind NGINX to a specific nodeport. To do this, we'll edit the helm chart for the baremetal deployment.

Download the raw configuration.
```
mkdir nginx
cd nginx
helm show values ingress-nginx --repo https://kubernetes.github.io/ingress-nginx >> nginx_config.yaml
```

Edit the `controller: service: nodePorts:` section with your choice of ports (I am using 31080 and 31443 to avoid collisions). See example `nginx_config.yaml`, or:
```
    nodePorts:
      # -- Node port allocated for the external HTTP listener. If left empty, the service controller allocates one from the configured node port range.
      http: 31080
      # -- Node port allocated for the external HTTPS listener. If left empty, the service controller allocates one from the configured node port range.
      https: 31443
```

You can test your configuration with:
```
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  -f ./nginx_config.yaml \
  --namespace ingress-nginx --create-namespace \
  --dry-run >> plan.yaml
```

Once that looks good, cross your fingers and _fire_.
```
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  -f ./nginx_config.yaml \
  --namespace ingress-nginx --create-namespace
```

Check your deployment with,
```
$ helm list -A
NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART                   APP VERSION
ingress-nginx   ingress-nginx   3               2024-12-10 20:07:22.509610325 +0000 UTC deployed        ingress-nginx-4.11.3    1.11.3     

$ kubectl get pods -n ingress-nginx
NAME                                       READY   STATUS    RESTARTS       AGE
ingress-nginx-controller-cbcf8bf58-s9klv   1/1     Running   6 (5m7s ago)   8m15s
```

### Configure downstream load balancer (NGINX on OPNsense)
This section is very specific to my homelab, but chances are the steps will be the same if you use your own upstream, so it might help.

For each worker node,

- Create an Upstream Server
  - Description: Something useful
  - Server: FQDN of the node (IP should work, haven't tested it though)
  - Port: Port set above (`31443` recommended)

When creating upstream servers:

- If using port `31443`, make sure to either uncheck "TLS: Verify Certificate", or ensure NGINX trusts the server certificates

## Add cluster storage
Recommended reading: [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes). Through some dark magic, NFS seems to punch in the same weight-class as AzureFile and CephFS, so I will use that. This guide expects that you have an NFS share already, which can be accessed from all of your nodes. `nfs-utils` has been pre-installed on your hosts, for your convenience.

Create a yaml with your NFS configuration:
```
kind: PersistentVolume
apiVersion: v1
metadata:
  name: pv0001
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 10Gi
  persistentVolumeReclaimPolicy: Retain
  mountOptions:
    - vers=4.0
  nfs:
    path: /path/on/nfs/share
    server: 10.0.0.1 # IP Address of your NFS server
```

# Screwed up?
🤣 troubleshooting? You fool! You are going to ☢️ the thing and start over.

Quickly get rid of a cluster by running this a few times,
```
ansible-playbook --inventory $inventoryDir ~/source/automation/ansible/playbooks/proxmox/destroy-vm.yaml \
-e "proxmox_node_name=cluster_foo vmid=000"
```

Where,

* `proxmox_node_name` is the name of your Proxmox node in `~/common/auth/proxmox.yaml`
* `vmid` is the ID of the VM to nonexist

You may also need to delete the old node's SSH keys,

```
ssh-keygen -f "~/.ssh/known_hosts" -R "10.0.0.101"
```

# Prepare the Management Machine
This is a machine used to administer the Kubernetes cluster; it's not required for a cluster to run, nor bound to a single cluster. You will, however, need one.

## Install kubectl
Kubectl will act as the primary interface between you and your clusters.

1. Download cubectl

`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`

2. Validate (can probably skip this step)

`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"`

Then,

`echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check`

3. Install

`sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`


## Install the kubectl-calico plugin on your management machine
Optional; required to administer calico networks. 

Grab the binary:

`curl -L https://github.com/projectcalico/calico/releases/latest/download/calicoctl-linux-amd64 -o kubectl-calico`

Promote it:

`chmod +x kubectl-calico`

Install it:

`sudo cp kubectl-calico /usr/local/bin`

Test it (expected output: "kubectl-calico [options] <command> [<args>...]"):

`kubectl calico -h`

## Install helm
Optional; required to install helm charts.

```
cd ~/downloads
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
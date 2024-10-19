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
ansible-playbook -vvvv --inventory $inventoryDir ~/source/automation/ansible/playbooks/proxmox/new-US-2204-k8s.yaml \
-e "vm_ram_max=8192 vm_ram_startup=2048 vm_name=k8s01 proxmox_node_name=cluster_foo"
```

Where,

* `vm_ram_max` is max ballooning RAM
* `vm_ram_startup` is RAM at startup
* `vm_name` is hostname of the VM (also used in Proxmox)
* `proxmox_node_name` is the name of your Proxmox node in `~/common/auth/proxmox.yaml`

### Test connection to the VM
To skip mucking around with passwords, I don't set one, which means Ubuntu won't let you log into the machine. To get around this, check DHCP for IPs and SSH in using,
```
ssh root@10.0.0.1 -i ~/.kube/id_mgmt_ed25519
```


# Configure VMs for Kubernetes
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


# Screwed up?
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
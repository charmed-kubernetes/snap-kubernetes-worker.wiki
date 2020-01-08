# WIP: Using the Kubernetes Worker Snap with EKS

## Prerequisites

Create an EKS cluster.  The following example uses Ubuntu 18.04.

```
eksctl create cluster --nodes 1  --node-type t3.medium --zones us-east-1a --zones us-east-1b --zones us-east-1c --node-ami ami-0d03e44a2333dea65 --region us-east-1
```

Grab the name of the cluster from that output.  If you miss it, you can find it with the following command.

```
eksctl get cluster --region us-east-1
```

We'll then need the kubeconfig file and the ca cert.

```
aws eks --region us-east-1 update-kubeconfig --name [cluster name]
```

This will save the kubeconfig file in `~/.kube/config`.

```
aws eks describe-cluster --name [cluster name] --query cluster.certificateAuthority.data --region us-east-1 | sed 's/"//g' | base64 -d > ca.crt
```

This will save the CA certificate file in `./ca.crt`.

## Adding a worker

### Starting an instance

Start an EC2 node within the same region as the control plane and connect with the same VPC.  Enable SSH access.

It's important to tag the node with key `kubernetes.io/cluster/[cluster name]` and value `owned`.  Without this, the Kubelet will fail to start.

### Provisioning an instance

Once up, SSH into the instance and remove `snapd` from Universe.

```
sudo apt remove snapd -y
```

And replace it with the custom `snapd`.

```
wget https://people.canonical.com/~jamie/snapd-demo/snapd_2.42.5+demo3_amd64.deb
sudo dpkg -i ./snapd_2.42.5+demo3_amd64.deb
```

Then, install the custom core.

```
wget https://people.canonical.com/~joedborg/eks-snap-core/core18_20191127_amd64.snap
sudo snap install ./core*.snap --dangerous
```

## Install kubernetes-worker

### Building the Snap

Build the snap by cloning this repo and then using `snapcraft`.

If you don't already have snapcraft, install it.

```
sudo snap install snapcraft --classic
```

Clone this repo and build.

```
git clone https://github.com/charmed-kubernetes/snap-kubernetes-worker.git -b eks-support
cd snap-kubernetes-worker
snapcraft --use-lxd
```

Then transfer the resulting `.snap` file to the worker instance and install it.

```
sudo snap install ./kubernetes-worker_*.snap --dangerous

for i in docker-privileged k8s-kubelet dot-kube docker-support firewall-control hardware-observe kernel-module-control mount-observe network-control process-control system-observe; do sudo snap connect kubernetes-worker:$i; done

sudo snap set kubernetes-worker kubeconfig="$(cat ~/.kube/config)"
sudo snap set kubernetes-worker cacert="$(cat ~/ca.crt)"
```

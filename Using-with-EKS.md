# WIP: Using the Kubernetes Worker Snap with EKS

## Prerequisites

Create an EKS cluster.  The following example uses Ubuntu 18.04 and Kubernetes 1.14 (currently, that's the the latest that can be used with EKS).

```
eksctl create cluster --nodes 1  --node-type t3.medium --zones us-east-1a --zones us-east-1b --zones us-east-1c  --region us-east-1 --ssh-access --node-ami-family Ubuntu1804 --version 1.14
```

Grab the name of the cluster from that output.  If you miss it, you can find it with the following command.

```
eksctl get cluster --region us-east-1
```

We'll then need the kubeconfig file and the ca cert.  This should have been saved to `~/.kube/config`, if not you can grab it with the following command.

```
aws eks --region us-east-1 update-kubeconfig --name [cluster name]
```

This will save the kubeconfig file in `~/.kube/config`.

To grab the CA certificate file, in the correct format, run the following command.

```
aws eks describe-cluster --name [cluster name] --query cluster.certificateAuthority.data --region us-east-1 | sed 's/"//g' | base64 -d > ca.crt
```

This will save the CA certificate file in `./ca.crt`.

## Adding a worker

### Starting an instance

Start an EC2 node within the same region as the control plane and connect with the same VPC and SGs.  It must also have the same IAM role.  Enable SSH access.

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

### Installing kubernetes-worker

Currently, we need to install from the 1.14 channel as this is the latest version that EKS supports.

```
sudo snap install kubernetes-worker --channel 1.14/edge
```

Connect the non-automatic interface.

```
sudo snap connect kubernetes-worker:kernel-module-control
```

Then set all the configuration needed to start the kubelet.

```
sudo snap set kubernetes-worker cloud-provider=aws
sudo snap set kubernetes-worker kubeconfig="$(cat ~/.kube/config)"
sudo snap set kubernetes-worker cacert="$(cat ~/ca.crt)"
```

## Developing the Snap
### Building the Snap

Build the snap by cloning this repo and then using `snapcraft`.

If you don't already have snapcraft, install it.

```
sudo snap install snapcraft --classic
```

Clone this repo and build.

```
git clone https://github.com/charmed-kubernetes/snap-kubernetes-worker.git
cd snap-kubernetes-worker
snapcraft --use-lxd
```

Then transfer the resulting `.snap` file to the worker instance and install it.

```
sudo snap install ./kubernetes-worker_*.snap --dangerous

for i in docker-privileged k8s-kubelet dot-kube docker-support firewall-control hardware-observe kernel-module-control mount-observe network-control process-control system-observe; do sudo snap connect kubernetes-worker:$i; done

sudo snap set kubernetes-worker cloud-provider=aws
sudo snap set kubernetes-worker kubeconfig="$(cat ~/.kube/config)"
sudo snap set kubernetes-worker cacert="$(cat ~/ca.crt)"
```

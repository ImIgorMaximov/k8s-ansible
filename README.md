# Kubernetes home-test HA Cluster via Ansible (Ubuntu 22.04, ARM)

Deploy a **highly available Kubernetes cluster** with Ansible:

- Control-plane nodes  
- Worker nodes  
- HAProxy API load balancer  
- Calico CNI  

---

## Requirements

- Ansible 2.17  
- Python 3.10.17  
- Ubuntu 22.04 ARM nodes  

---

## Quick Start
ansible-playbook playbooks/main.yml

---

## Verify
kubectl get nodes --server=https://haproxy.cluster.local:6443 --insecure-skip-tls-verify
kubectl get pods -A --server=https://haproxy.cluster.local:6443 --insecure-skip-tls-verify
Test HA failover: stop kubelet on one control-plane, check API via HAProxy

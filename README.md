

# HAProxy Configuration for OpenShift Cluster

This repository contains the **HAProxy load balancer configuration** used for an OpenShift cluster deployment.

HAProxy distributes incoming traffic to OpenShift control plane nodes and manages traffic for:

- OpenShift API Server
- Machine Config Server
- OpenShift Ingress (HTTP/HTTPS)

This setup is typically used in **bare-metal or on-premise OpenShift installations**.

---

## Architecture Overview

Client Request
        |
        |
    HAProxy Load Balancer
        |
        |-----------------------------|
        |             |               |
     Master1       Master2         Master3
        |
      Worker Nodes (Ingress traffic)

HAProxy handles load balancing for:

- API Server
- Machine Config Server
- Router / Ingress traffic

---

## Ports Used

| Port | Purpose |
|-----|--------|
| 6443 | OpenShift Kubernetes API |
| 22623 | Machine Config Server |
| 443 | OpenShift HTTPS Ingress |
| 80 | OpenShift HTTP Ingress |

---

## Installation

Install HAProxy on your bastion or load balancer server.

```bash
#yum install haproxy -y

Backup default configuration:

#cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bkp

Edit configuration:

#vi /etc/haproxy/haproxy.cfg
HAProxy Configuration

##Example configuration used for OpenShift cluster:

global
    log 127.0.0.1 local2
    chroot /var/lib/haproxy
    maxconn 2000
    user haproxy
    group haproxy
    daemon

defaults
    mode tcp
    log global
    option dontlognull
    option redispatch
    retries 3
    timeout connect 10s
    timeout client 1m
    timeout server 1m
Frontend Configuration

Frontends listen for incoming client requests.

API Server
frontend apiHUB
    bind *:6443
    default_backend controlplaneapiHUB
Machine Config Server
frontend apiinternalHUB
    bind *:22623
    default_backend controlplaneapiinternalHUB
HTTPS Ingress
frontend secureHUB
    bind *:443
    default_backend secureHUB
HTTP Ingress
frontend insecureHUB
    bind *:80
    default_backend insecureHUB
Backend Configuration

Backends define where traffic is forwarded.

API Backend
backend controlplaneapiHUB
    balance source
    option tcp-check
    server bootstraphub 190.170.20.***:6443 check
    server masterhub1 190.170.20.***:6443 check
    server masterhub2 190.170.20.***:6443 check
    server masterhub3 190.170.20.***:6443 check
Machine Config Backend
backend controlplaneapiinternalHUB
    balance source
    option tcp-check
    server bootstraphub 190.170.20.***:22623 check
    server masterhub1 190.170.20.***:22623 check
    server masterhub2 190.170.20.***:22623 check
    server masterhub3 190.170.20.***:22623 check
Ingress HTTPS
backend secureHUB
    balance source
    option tcp-check
    server masterhub1 190.170.20.***:443 check
    server masterhub2 190.170.20.***:443 check
    server masterhub3 190.170.20.***:443 check
Ingress HTTP
backend insecureHUB
    balance source
    option tcp-check
    server masterhub1 190.170.20.***:80 check
    server masterhub2 190.170.20.***:80 check
    server masterhub3 190.170.20.***:80 check
Validate Configuration

Check configuration before starting HAProxy.

#haproxy -c -f /etc/haproxy/haproxy.cfg
Start HAProxy Service

Enable and start HAProxy:

#systemctl enable --now haproxy

Restart if configuration changes:

#systemctl restart haproxy
Repository Structure


.
├── README.md
└── haproxy.cfg
Requirements

Linux Server (RHEL / CentOS / Rocky / Alma)

HAProxy installed

OpenShift cluster nodes

Network connectivity to master and worker nodes

Use Case

This configuration is suitable for:

OpenShift Bare Metal Installation

On-Prem Kubernetes Load Balancer

Production OpenShift Clusters

Author

#Shivang
DevOps / OpenShift / Kubernetes


---

## What to Upload in GitHub Repository

#Repo should look like this:


openshift-haproxy-lb/
│
├── README.md
└── haproxy.cfg


---

## Git Commands to Upload

git init
git add .
git commit -m "HAProxy configuration for OpenShift Load Balancer"
git branch -M main
git remote add origin https://github.com/yourusername/openshift-haproxy-lb.git
git push -u origin main

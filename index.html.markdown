---
layout: "kubeadm"
page_title: "Provider: kubeadm"
sidebar_current: "docs-kubeadm-index"
description: |-
  The kubeadm provider is used for interacting with kubeadm for creating Kubernetes clusters.
---

# kubeadm Provider

The kubeadm provider is used for interacting with kubeadm for creating Kubernetes clusters.

## Example Usage

```hcl
data "kubeadm" "main" {
  api {
    external = "loadbalancer.external.com"
  }
  
  network {
    dns_domain = "my_cluster.local"  
    services = "10.25.0.0/16"
  }
}

# from the libvirt provider
resource "libvirt_domain" "master" {
  name = "master"
  memory = 1024
  ...
  provisioner "kubeadm" {
    config = "${data.kubeadm.main.config.init}"
  }
}

# from the libvirt provider
resource "libvirt_domain" "minion" {
  count      = 3
  name       = "minion${count.index}"
  ...
  provisioner "kubeadm" {
    config = "${data.kubeadm.main.config.join}"
    join = "${libvirt_domain.master.network_interface.0.addresses.0}"
  }
}
```

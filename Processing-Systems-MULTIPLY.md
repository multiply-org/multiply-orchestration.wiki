This wiki page shall serve to collect findings from technology investigations. We investigate into 

* Kubernetes 
* OpenStack 
* AirFlow (optional)

with regard to the following issues:

* Provisioning of Virtual Machines
* Access to Satellite Data
* Provisioning of Storage
* Load Balancing and Scaling

Before we compare [Kubernetes](https://kubernetes.io/) and [OpenStack](https://www.openstack.org/) ourselves, it is interesting to see what the rest of the world thinks about it. A selection:

* [Where Kubernetes Ends and OpenStack Begins](https://thenewstack.io/openstack-summit-boston-kubernetes-ends-openstack-begins/)
* [Why OpenStack and Kubernetes are better together](http://superuser.openstack.org/articles/openstack_kubernetes_better_together/)

Given here are other interesting comparisons of container orchestration systems:

* [Kubernetes vs. Docker Swarm](https://platform9.com/blog/kubernetes-docker-swarm-compared/)
* [Kubernetes vs. Mesos](https://platform9.com/blog/compare-kubernetes-vs-mesos/)


# Overview

## Kubernetes

## OpenStack 

OpenStack is an open-source software platform for managing cloud infrastructure. It consists of multiple [services](https://docs.openstack.org/install-guide/get-started-with-openstack.html) that communicate to each other with a well-defined API. The relationship between each service can be seen in this [diagram](https://docs.openstack.org/install-guide/_images/openstack-arch-kilo-logical-v1.png). 

OpenStack has a very active community and there are many different [projects](https://www.openstack.org/software/project-navigator) (commercial and open-source) developed by multiple entities that serve multiple purposes within OpenStack environment. What may be interesting for Multiply project is probably the **Application Services**, **Data Analytics**, and **Storage, Backup & Recovery**. 

A simple test-only OpenStack installation instruction with two nodes can be found [here](https://docs.openstack.org/install-guide/) (not yet tried).

## airflow

# Provisioning of Virtual Machines

## Kubernetes

## OpenStack 

Relevant projects: [Heat](https://www.openstack.org/software/releases/ocata/components/heat), [Ironic](https://www.openstack.org/software/releases/ocata/components/ironic), [Magnum](https://www.openstack.org/software/releases/ocata/components/magnum), and possibly [Zun](https://www.openstack.org/software/releases/ocata/components/zun)

Heat service provisions the infrastructure resources with its own API as well as CloudFormation-compatible Query API

Ironic is a service that provisions a bare metal. However, when appropriately configured with the Compute and Network services, it is also possible to provision virtual machines.

Magnum service enables the integration of other orchestration engines (Docker Swarm, Kubernetes, Apache Mesos) in OpenStack platform. 

Zun service manages containers from different technologies and makes them part of OpenStack-managed resources. This, in the end, allows better integration with other OpenStack services.

## airflow

# Access to Satellite Data

## Kubernetes

## OpenStack 

Possible to mount S3 as an object storage using a [middleware](https://docs.openstack.org/kilo/config-reference/content/configuring-openstack-object-storage-with-s3_api.html)

## airflow

# Provisioning of Storage

## Kubernetes

## OpenStack 

Relevant projects: [Cinder](https://www.openstack.org/software/releases/ocata/components/cinder), [Manila](https://www.openstack.org/software/releases/ocata/components/manila)

## airflow

# Load Balancing and Scaling

## Kubernetes

## OpenStack 

Relevant projects: [Heat](https://www.openstack.org/software/releases/ocata/components/heat), [Octavia](https://www.openstack.org/software/releases/ocata/components/octavia), [Telemetry](https://wiki.openstack.org/wiki/Telemetry)

## airflow
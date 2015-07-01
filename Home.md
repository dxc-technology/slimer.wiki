## Overview
The CSC Slimer project is a fork of the [abrezhnev/slimer](https://github.com/abrezhnev/slimer) to deploy the Red Hat Openstack Platform (Havanna and Icehouse) with high availability on base RHEL installations. The CSC Slimer fork has been modified to support Juno and combined with two other CSC projects to provide bare metal deployment of the RHEL OS and EMC ScaleIO storage.

Project [Wiley](https://github.com/csc/wiley) provides the bare metal deployment of RHEL OS.
Project Slimer deploys RHEL OSP as described here.
Project [Ansible-scaleio](https://github.com/csc/ansible-scaleio) will deploy EMC ScaleIO.

The current project deploys a single RHEL OSP instance which includes three controller nodes, three compute nodes, three storage nodes and three EMC ScaleIO nodes. (more can be done as needed by modifying the configuration files).

This wiki contains documentation for the Slimer project.

It includes documentation for:

* [Assumptions and Prerequisites](Assumptions-and-Prerequisites) 
* [Configuring & Running the Slimer Ansible Playbook](Configuration for Site Deployment)


This project has a few dependencies that must be met to be successful.

## AutoDeployNode
The AutoDeployNode will contain all the necessary automation resources to use Slimer. 
It has the following requirements:

* It is deployed on a dedicated physical device in the environment (ie NUK) or a virtual machine
* It has an IP address on the Management Network
* A 4GB or bigger USB drive (to boot the RHEL7 install to a physical device)
* At least 50GB of available disk space
* Red Hat user account with a valid subscription attached (to download the iso)

## Target Deployment Environment
The target deployment environment is all the physical servers where RHEL OSP will be deployed. They need to be configured as follows:

* The physical hardware has been installed with RHEL and connected to the network
* The target servers are accessible from the Management Network

## Network Requirements
There are numerous network requirements for the deployment:
* DNS server IP addresses need to be provided
* NTP server IP address needs to be provided
* The following VLANS are required:
 * Out-of-band management
 * Management
 * Tenant
 * Storage Public
 * Storage Cluster
 * External
* Out-of-band Network IP address for each node
* Management IP address for each node
* A Management VIP for the following services
 * DB
 * MessageQ
* Management admin VIP for the following services
 * Ceilometer
 * Cinder
 * Glance
 * Heat
 * Heat_cfn
 * Horizon
 * Keystone
 * Neutron
 * Nova
* Management private VIP for the following services
 * Ceilometer
 * Cinder
 * Glance
 * Heat
 * Heat_cfn
 * Horizon
 * Keystone
 * Neutron
 * Nova
* Public Storage IP address for each node
* External IP address for each controller node
* External IP address for each compute node
* External VIP for the following services
 * Ceilometer
 * Cinder
 * Glance
 * Heat
 * Heat_cfn
 * Horizon
 * Keystone
 * Neutron
 * Nova
 * Swift 
* Storage Cluster IP address for each storage node
* Storage Cluster IP address for each compute node

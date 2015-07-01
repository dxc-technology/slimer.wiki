## Overview
The AutoDeployNode will contain all the necessary automation resources to use Wiley. This node can be deployed either as a virtual machine or on physical hardware. It must be deployed with access to the same management network that the physical servers reside on. It is recommended to deploy this node using a small physical server or device (ie NUK). It is recommended that the AutoDeployNode be a dedicated node. 

The AutoDeployNode will use the open-source projects [Hanlon](https://github.com/csc/Hanlon/wiki), [Docker](https://github.com/docker/docker) and [Ansible](https://github.com/ansible/ansible) for deployments. Hanlon is used for bare metal OS installation. It runs as a portable app inside a Docker container. Ansible is the automation language used to configure and deploy the environment.   

The AutoDeployNode is:
* An initial Automation RHEL OSP deployment
* Installed on a small device which is plugged in to the PXE Network
* Built prior to arriving at the deployment site in cases where Internet access is not available
* Temporary and only used for deployment
* Built from script from source control
* Uses Hanlon and other containers from DockerHub
* Configuration is cloned from source control (don't have enterprise source control, yet)
* Resources are pulled from cloud storage (where is this?)

## AutoDeployNode Creation
To create the AutoDeployNode you will need a 4GB or bigger USB drive and to download the rhel-server-7.0-x86_64-dvd.iso from Red Hat website. You will need to login with an account that has a subscription attached to it.

Once the rhel-server-7.0-x86_64-dvd.iso has been downloaded you will need to make the USB drive bootable to the image. Refer to https://access.redhat.com/documentation/enUS/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/sect-making-usb-media.html for more information. It includes instructions for making the USB drive bootable on Linux, Windows and MAC. 

If deploying as a virtual machine, use the following resources:
* RHEL 7 64-bit
* 1 vCPU
* 2 GB RAM
* 40 GB HD
* DVD/CD (connect to the RHEL7 .iso)

If deploying as a physical device, use the following specifications:
* Out of Band (OOB) Management Interface
* Two 1G NICs
* 8 core CPU
* 32GB RAM (minimum 16GB RAM)
* 1TB Hard Drive (SSD)

## OS Install
Follow these steps to install and configure RHEL 7:
* Boot the AutoDeployNode from the USB drive. When prompted select to `Install Red Hat Enterprise Linux 7.0`
* On the installation summary page, you may see different selections with yellow exclamation or warning marks. 
```
These are areas that required some setup.
 * Date & Time : Current Date / Time ? Time Zone
 * Installation Source : Local Media
 * Software Selection : Minimal Install
 * Installation Destination : Partitioning : Automatically configure partitioning
 * Network & Hostname : Enable the network interface and configure with relative network information
 * Root Password : Set the root password
```
Here is a link to the Red Hat Install guide https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/sect-installation-graphical-mode-x86.html

## Set Static IP
Boot the AutoDeployNode and configure the network interface with a static IP address. The RHEL 7 documentation - [Configuring a Network Interface Using ifcfg Files](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Networking_Guide/sec-Using_the_Command_Line_Interface.html) is a great resource.

For example `vi /etc/sysconfig/network-scripts/ifcfg-eno1677773`.  Modify the file to resemble
this configuration with your specific network configuration.

```
BOOTPROTO="static"
IPADDR=172.30.0.5
NETMASK=255.255.255.0
GATEWAY=172.30.0.2
DNS1=8.8.8.8
```

## Set Hostname
Next configure the hostname:

```bash
hostnamectl set-hostname autodeploynode.autodeploy.local
```

## Register to subscription-manager
Register the AutoDeployNode with Red Hat Subscription Manager.
```
subscription-manager register --username=
```
Automatically attaches to the repositories. 
```
subscription-manager attach --auto
```
Enable optional RPM repositories as needed.
```
subscription-manager repos --enable=rhel-7-server-optional-rpms
```

## Install Required OS Packages
Next install the following support tools; gcc, python development tools, git, docker, wget, ipmitool, ntp, dhcp and sshpass.

```bash
yum install -y gcc python-devel git docker wget ipmitool ntp dhcp epel-release 
yum install -y sshpass docker-python
```

NOTE: sshpass is part of epel-release repos so must be installed after epel-release

## Update SSH config
Add the following to ~/.ssh/config
```bash
Host *
  ServerAliveInterval 60
StrictHostKeyChecking no
UserKnownHostsFile=/dev/null
```

Then run:
```bash
chmod 600 ~/.ssh/config
```

## Create Deployment Directories
Now create the directories for Hanlon and the deployment.

```bash
mkdir /opt/hanlon
mkdir /opt/hanlon/image
mkdir /opt/deploy
```

## Firewall Configuration
The following rules are added so that the hanlon server inside the container can reach back
 to itself using the host IP. They also allow the hanlon-client container
 to access the hanlon-server container using the host IP. The 'reload' must be
 done BEFORE starting the docker service and containers because reloading the
 firewall drops all the rules added by docker for the docker0 bridge

```bash
firewall-cmd --permanent --zone=public --add-port=67/udp
firewall-cmd --permanent --zone=public --add-port=68/udp
firewall-cmd --permanent --zone=public --add-port=69/udp
firewall-cmd --permanent --zone=public --add-port=8099/tcp
firewall-cmd --permanent --zone=public --add-port=8026/tcp
firewall-cmd --reload
```

## Docker Operations
Next the Docker service needs to be started and enabled. Once Docker is running pull the Mongo, Hanlon, Hanlon-Client and ATFTPD containers.

```bash
systemctl start docker
systemctl enable docker
docker pull mongo
docker pull cscdock/hanlon
docker pull cscdock/atftpd
docker pull cscdock/hanlon-client
chcon -Rt svirt_sandbox_file_t /opt/hanlon
```

## Install Ansible
Now install Ansible and supporting libraries.

```bash
sudo yum install -y ansible
```

## Create Vault Password
The vault password will be used to encrypt ~/.vault_pass.txt
 
```bash
echo put_password_here > ~/.vault_pass.txt
```

The vault password is used to decrypt the secrets.yml file.  The format of this file is shown below.

secrets.yml
```
---
site_passwd: your_site_password
```

Using `ansible-vault`, this file can be edited or re-keyed.  If the vault password is unknown, this file can easily be recreated using your own vault password.

## Other Required Resources
There are a few other resources required by the AutoDeployNode that have been stored in a temporary location (From Russell's DropBox, TEMPORARY!!). They include:
* Hanlon MicroKernel image
```bash
wget -P /opt/hanlon/image https://github.com/csc/Hanlon-Microkernel/releases/download/v2.0.1/hnl_mk_prod-image.2.0.1.iso
```

## Install Slimer Automation Source
Finally the Slimer source project needs to be cloned to the AutoDeployNode. You must provide a personal access token/password to retrieve the source files.

```bash
cd ~
git clone https://github.com/csc/slimer.git
```
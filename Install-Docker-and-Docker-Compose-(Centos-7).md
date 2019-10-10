# Install Docker & Docker Compose - Centos 7

## Step 1 — Install Docker
##### Install needed packages:
`$ sudo yum install -y yum-utils device-mapper-persistent-data lvm2`

##### Configure the docker-ce repo:
`$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`

##### Install docker-ce:
`$ sudo yum install docker-ce`

##### Add your user to the docker group with the following command.
`$ sudo usermod -aG docker $(whoami)`

##### Set Docker to start automatically at boot time:
`$ sudo systemctl enable docker.service`

##### Finally, start the Docker service:
`$ sudo systemctl start docker.service`

##### Basic steps :
`systemctl stop firewalld`
`systemctl disable firewalld`

`swapoff -a`

`sed -i.bak -r 's/(.+ swap .+)/#\1/' /etc/fstab`

`setenforce 0`

`sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config`

###### vi /etc/sysctl.d/dock.conf

`net.bridge.bridge-nf-call-ip6tables = 1`

`net.bridge.bridge-nf-call-iptables = 1`


`vim /etc/docker/daemon.json`

_{_
  _"exec-opts": ["native.cgroupdriver=systemd"],_
  _"log-driver": "json-file",_
  _"log-opts": {_
    _"max-size": "100m"_
  _},_
  _"storage-driver": "overlay2",_
  _"storage-opts": [_
    _"overlay2.override_kernel_check=true"_
  _]_
_}_




`systemctl enable docker ;  systemctl start docker`

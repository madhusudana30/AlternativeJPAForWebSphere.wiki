Install Docker for Linux:

Red Hat:
- `sudo yum install -y docker`
- `sudo service docker start`
- `sudo usermod -G docker $(whoami)`
- Restart operating system.
- Try: `docker` and `docker container ls`

Ubuntu:
- Download the docker install script: `wget -qO- https://get.docker.com/ | sh`
- `sudo usermod -aG docker $(whoami)`
- Restart operating system.
- Try: `docker` and `docker contaienr ls`


**CentOS:**

https://www.tecmint.com/install-docker-and-learn-containers-in-centos-rhel-7-6/1. 

**Remove Docker **

https://stackoverflow.com/questions/48962730/docker-not-completely-removed* 
* https://docs.docker.com/install/linux/docker-ce/centos/
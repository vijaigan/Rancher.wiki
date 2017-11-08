# Welcome to the Rancher installation on Debian Stretch! using docker

## Installation notes for Installing running Rancher on Debian Stretch.
The document provides step-by-step procedure for installing and running rancher via docker image for testing purpose.

Reference Links 

1. Rancher Quick Start [Guide](http://rancher.com/docs/rancher/v2.0/en/quick-start-guide/)
2. Docker Installation [Guide](https://docs.docker.com/engine/installation/linux/docker-ce/)

### Debian Release information  
```
gvijai@raghar:~$ lsb_release -a
No LSB modules are available.
Distributor ID:	Debian
Description:	Debian GNU/Linux 9.1 (stretch)
Release:	9.1
Codename:	stretch
```
 

## Install Docker 
### Dependent packages installation for Debian 

```
gvijai@raghar:~$ sudo apt-get update

gvijai@raghar:~$ sudo apt-get install apt-transport-https ca-certificates curl gnupg2 software-properties-common

gvijai@raghar:~$ curl -fsSL https://download.docker.com/linux/$(. /etc/os-release; echo "$ID")/gpg | sudo apt-key add - 
OK

gvijai@raghar:~$ sudo apt-key fingerprint 0EBFCD88
pub   rsa4096 2017-02-22 [SCEA]
      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
      uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
      sub   rsa4096 2017-02-22 [S]
``` 
### Add Docker Official Repository and verify 
```
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/$(. /etc/os-release; echo "$ID") \
   $(lsb_release -cs) \
   stable"

gvijai@raghar:~$ grep -h ^deb /etc/apt/sources.list /etc/apt/sources.list.d/*
deb http://deb.debian.org/debian/ stretch main contrib non-free
deb [arch=amd64] https://download.docker.com/linux/debian stretch stable
deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main
deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main
```

### Add specific version of Docker -
> in this case docker-ce-17.03 
```
gvijai@raghar:~$ apt-cache madison docker-ce
 docker-ce | 17.09.0~ce-0~debian | https://download.docker.com/linux/debian stretch/stable amd64 Packages
 docker-ce | 17.06.2~ce-0~debian | https://download.docker.com/linux/debian stretch/stable amd64 Packages
 docker-ce | 17.06.1~ce-0~debian | https://download.docker.com/linux/debian stretch/stable amd64 Packages
 docker-ce | 17.06.0~ce-0~debian | https://download.docker.com/linux/debian stretch/stable amd64 Packages
 docker-ce | 17.03.2~ce-0~debian-stretch | https://download.docker.com/linux/debian stretch/stable amd64 Packages
 docker-ce | 17.03.1~ce-0~debian-stretch | https://download.docker.com/linux/debian stretch/stable amd64 Packages
 docker-ce | 17.03.0~ce-0~debian-stretch | https://download.docker.com/linux/debian stretch/stable amd64 Packages

gvijai@raghar:~$ sudo apt-get install docker-ce=17.03.2~ce-0~debian-stretch
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  aufs-dkms aufs-tools cgroupfs-mount dkms fakeroot git git-man liberror-perl libfakeroot linux-compiler-gcc-6-x86 linux-headers-4.9.0-4-amd64
  linux-headers-4.9.0-4-common linux-headers-amd64 linux-kbuild-4.9 make
Suggested packages:
  aufs-dev python3-apport menu git-daemon-run | git-daemon-sysvinit git-doc git-el git-email git-gui gitk gitweb git-arch git-cvs git-mediawiki
  git-svn make-doc
The following NEW packages will be installed:
  aufs-dkms aufs-tools cgroupfs-mount dkms docker-ce fakeroot git git-man liberror-perl libfakeroot linux-compiler-gcc-6-x86
  linux-headers-4.9.0-4-amd64 linux-headers-4.9.0-4-common linux-headers-amd64 linux-kbuild-4.9 make
0 upgraded, 16 newly installed, 0 to remove and 4 not upgraded.
Need to get 36.8 MB of archives.
After this operation, 191 MB of additional disk space will be used.
Do you want to continue? [Y/n] 
<snip>
``` 
### adding user to docker group
```
gvijai@raghar:~$ docker ps 
Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.27/containers/json: dial unix /var/run/docker.sock: connect: permission denied

gvijai@raghar:~$ sudo usermod -aG docker gvijai

gvijai@raghar:~$ docker ps 
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
gvijai@raghar:~$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
ubuntu              latest              dd6f76d9cc90        3 days ago          122 MB
hello-world         latest              725dcfab7d63        4 days ago          1.84 kB
gvijai@raghar:~$ 
``` 
> Ensure you logoff and logon 


## Starting Rancher 

```
sudo docker run -d --restart=unless-stopped -p 8080:8080 rancher/server:preview 
```

### Starting Rancher Agent 

```
sudo docker run --rm --privileged -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/rancher:/var/lib/rancher rancher/agent:v2.0-alpha4 http://localhost:8080/v3/scripts/B2B8226758216787737D:1483142400000:5Wkw2ZkV7lkSkaZQylUYn7sRJaY
```
when I ran this initially, I got error as follow 
```
    raise ConnectionError(e, request=request)
requests.exceptions.ConnectionError: HTTPConnectionPool(host='localhost', port=8080): Max retries exceeded with url: /v3 (Caused by NewConnectionError('<requests.packages.urllib3.connection.HTTPConnection object at 0x7f65431ad810>: Failed to establish a new connection: [Errno 111] Connection refused',))
```
Afer checking https://github.com/rancher/rancher/issues/6623, I had changed the Host Registration URL from localhost to realip.

```
gvijai@raghar:~$ sudo docker run --rm --privileged -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/rancher:/var/lib/rancher rancher/agent:v2.0-alpha4 http://192.168.1.122:8080/v3/scripts/B2B8226758216787737D:1483142400000:5Wkw2ZkV7lkSkaZQylUYn7sRJaY

INFO: Running Agent Registration Process, CATTLE_URL=http://192.168.1.122:8080/v1
INFO: Attempting to connect to: http://192.168.1.122:8080/v1
INFO: http://192.168.1.122:8080/v1 is accessible
INFO: Inspecting host capabilities
INFO: Boot2Docker: false
INFO: Host writable: true
INFO: Token: xxxxxxxx
INFO: Running registration
INFO: Printing Environment
INFO: ENV: CATTLE_ACCESS_KEY=294C00DFEADE7AC77250
INFO: ENV: CATTLE_HOME=/var/lib/cattle
INFO: ENV: CATTLE_REGISTRATION_ACCESS_KEY=registrationToken
INFO: ENV: CATTLE_REGISTRATION_SECRET_KEY=xxxxxxx
INFO: ENV: CATTLE_SECRET_KEY=xxxxxxx
INFO: ENV: CATTLE_URL=http://192.168.1.122:8080/v3
INFO: ENV: DETECTED_CATTLE_AGENT_IP=172.17.0.1
INFO: ENV: RANCHER_AGENT_IMAGE=rancher/agent:v2.0-alpha4
INFO: Launched Rancher Agent: 9e6e011086228f111cca05803433467e7c34bdcdb06b6437abd4375c1ab57056
gvijai@raghar:~$ 
``` 

### list of docker processes 
```
gvijai@raghar:~$ docker ps 
CONTAINER ID        IMAGE                       COMMAND                  CREATED             STATUS              PORTS                              NAMES
a7c531d29593        rancher/net:v0.12.3         "/rancher-entrypoi..."   44 seconds ago      Up 42 seconds                                          r-core-services-cni-driver-1-d02f2aaf
42941737ed17        rancher/net:v0.12.3         "/.r/r /rancher-en..."   44 seconds ago      Up 42 seconds                                          r-core-services-ipsec-1-be6ece8e
21aa9a1d1fe8        rancher/dns:v0.16.4         "/rancher-entrypoi..."   2 minutes ago       Up 47 seconds                                          r-core-services-dns-1-b3144782
9e6e01108622        rancher/agent:v2.0-alpha4   "/run.sh run"            6 minutes ago       Up 6 minutes                                           rancher-agent
126c894f4bb4        rancher/server:preview      "/usr/bin/entry /u..."   28 minutes ago      Up 27 minutes       3306/tcp, 0.0.0.0:8080->8080/tcp   epic_almeida
gvijai@raghar:~$ 
```
## End of Document 








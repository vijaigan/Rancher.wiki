Welcome to the Rancher wiki!

Installation notes for Installing running Rancher on Debian Stretch.

Reference Links 

http://rancher.com/docs/rancher/v2.0/en/quick-start-guide/
https://docs.docker.com/engine/installation/linux/docker-ce/


```
gvijai@raghar:~$ lsb_release -a
No LSB modules are available.
Distributor ID:	Debian
Description:	Debian GNU/Linux 9.1 (stretch)
Release:	9.1
Codename:	stretch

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



# Setting up Docker on; (WIP - needs formatting)


## Arch (thanks to cgnetsec25)

This file will cover quick start installation and setup of Docker for ArchLinux


1. Run `sudo pacman -Syu`
2. After updating, run `sudo pacman -S docker` and `sudo pacman -S docker-compose`, this installs the docker packages needed
3. Setup the storage driver. Arch documentation recommends that we use overlay2. Edit/create /etc/docker/daemon.json and put the following in the json:
```json
{
	"storage-driver": "overlay2"
}
```

Afterwards, restart docker by running `systemctl restart docker`

I highly recommend running any docker command as su/root otherwise you will probably run into permission denied issues!

NOTE: this should be all the configuration required to get started on the tmhc project! 

If you are looking for more indepth documentation, please refer to: 
https://wiki.archlinux.org/index.php/docker

## Kali rolling (thanks to Zykritch)

`apt-get update`  
`apt-get install -y apt-transport-https ca-certificates`  
`apt-get install dirmngr`  
`apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 \`  
`echo 'deb https://apt.dockerproject.org/repo debian-stretch main' > \`  
`/etc/apt/sources.list.d/docker.list`  
`apt-get update`  
`apt-get install docker-engine`  
`service docker start`  
`docker run hello-world`  
# Machines Virtuelles (configurations):

## Srv-Docker

- Nom : Srv-Docker
- OS : Debian bulleseye 11
- Subnet : 10.10.10.0/24 (NAT)
- IP : 10.10.10.10
- Mask : 255.255.255.0
- Gateway : 10.10.10.2
- Name Server : 10.10.10.2
- Memory : 2Gb
- User : Dylan
- Services default : Openssh Server

# Cli-Windows

- Nom : Cli-Windows
- OS : Windows 10 education
- Subnet : 10.10.10.0/24 (NAT)
- IP : 10.10.10.11
- Mask : 255.255.255.0
- Gateway : 10.10.10.2
- Name Server : 10.10.10.2
- Memory : 2Gb
- User : Dylan
## Sources pour la documentation :

Install Docker on Debian : https://docs.docker.com/engine/install/debian/
# Installation de docker sur Srv-Docker

Setup Docker's apt repository :

```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

Installation des paquets pour Docker :

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Pour tester si le Docker et bien installer on peut lancer l'image "Hello World" :

```
sudo docker run hello-world
```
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
- VmTools : Installed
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

# Commandes utiles 

```
sudo service docker status

sudo docker start "docker name"

sudo docker container ls -a

sudo docker rm "docker name"
```
# Installation de Nginx 

Télécharger une image Nginx :
```
sudo docker run -d --name nginx-base -p 80:80 nginx:latest
```

Copie du fichier de configuration du Ngnix sur la machine Srv-Docker :
```
sudo docker cp nginx-base:/etc/nginx/conf.d/default.conf /Ngnix
```

# Installation de Wordpress :

Créer le répertoire :
```
sudo mkdir /Docker-compose/Wordpress-compose
```

Créer le Wordpress.yml et ajouter les lignes suivantes :
```
version: '3.1'

services:

  wordpress:
    image: wordpress:latest
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: dylan
      WORDPRESS_DB_PASSWORD: Pa$$w0rd
      WORDPRESS_DB_NAME: WordpressDB
    volumes:
      - wordpress:/var/www/html

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: WordpressDB
      MYSQL_USER: dylan
      MYSQL_PASSWORD: Pa$$w0rd
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:
```

Lancer le Wordpress.yml qui vient d'être créer :
```
sudo docker-compose -f /Docker-compose/Wordpress-compose/Wordpress.yml up
```

# Installation de moodle :

```
version: '3'
services:
  db:
    image: mysql:8.0
    volumes:
      - db_data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: Pa$$w0rd
      MYSQL_DATABASE: moodle
      MYSQL_USER: dylan
      MYSQL_PASSWORD: Pa$$w0rd
    restart: always
  moodle:
    image: aesr/moodle
    ports:
      - "7070:80"
    links:
      - db:database
    volumes:
      - ./moodledata:/var/www/moodledata
      - ./moodle:/var/www/html
    restart: always
    environment:
      MOODLE_DB_HOST: database
      MOODLE_DB_PORT: 3306
      MOODLE_DB_NAME: moodle
      MOODLE_DB_USER: dylan
      MOODLE_DB_PASSWORD: Pa$$w0rd
      MOODLE_WWW_ROOT: ${MOODLE_WWW_ROOT:-http://localhost:7070}
      MOODLE_DATA_ROOT: /var/www/moodledata
    labels:
      cron.moodle.command: "/usr/local/bin/php /var/www/html/admin/cli/cron.php"
      cron.moodle.interval: "every minute"
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    ports:
      - "7071:80"
    links:
      - db:database
    environment:
      PMA_HOST: database
  tasks:
    image: funkyfuture/deck-chores:1.3
    restart: unless-stopped
    environment:
      TIMEZONE: Europe/Zurich
      LABEL_NAMESPACE: cron
    volumes:
	  - /var/run/docker.sock:/var/run/docker.sock
volumes:
    db_data:
      driver: local
```
# Liste des tâches :
- [x] Install Srv-Docker
- [x] Install Cli-Windows
- [x] Install Docker
- [x] Create wordpress.yml 
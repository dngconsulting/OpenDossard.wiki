Install a server From scratch:
* Install Debian/Ubuntu
* `sudo apt install git`
* cd user folder and `git clone https://github.com/dngconsulting/OpenDossard.git`
* Install Docker and Docker Compose : `sudo apt-get update` + `sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common` +
* `sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
* `sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"`
* `sudo apt-get install docker-ce docker-ce-cli containerd.io`
* Test that Docker is OK `sudo docker run hello-world`(should display hello docker!)
Install Docker Compose
*`sudo curl -L "https://github.com/docker/compose/releases/download/1.25.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
Docker compose the project. 

* `docker-compose -f docker-compose.prod.yml build --force-rm --parallel`
* `docker-compose -f docker-compose.prod.yml up --force-recreate --remove-orphans`

SSL configuration
* Copy SSL lets encrypt files into config folder 

Postgres DB Data
* Import Postgres data into volume mount point 


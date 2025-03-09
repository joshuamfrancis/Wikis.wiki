# Prerequsite:
* super user privileged account on the Ubuntu server

# Steps
1. Update the package index  

`sudo apt-get update`

2. Install packages to allow apt to use the repository over HTTPS

`sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release`  

3. Add Docker's official GPG key

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`

4. Setup a stable repository

`echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

5. Update the package index

`sudo apt-get update`

6. Install docker, containerd

 `sudo apt-get install docker-ce docker-ce-cli containerd.io`

7. Test installation by launching a container

`sudo docker run -p 80:80 -d nginx`

# Reference:  
https://docs.docker.com/engine/install/ubuntu/
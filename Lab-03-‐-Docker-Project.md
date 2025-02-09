# Lab 02 | Docker Lab
### Work Summary
This lab involved getting traefik and mySQL to run in a docker container. "Traefik is a leading modern open source reverse proxy and ingress controller that makes deploying services and APIs easy. Traefik integrates with your existing infrastructure components and configures itself automatically and dynamically." More on Traefik can be found [here](https://traefik.io/traefik/). mySQL is simply the database that I used to persistently store data from traefik.

### Instructions - Installing Docker
1. Follow steps 1-3 on this [guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)
2. Check the status of docker
3. Ensure that a sudo user can access and print the version information for docker
4. Follow step 1 on this [guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04)

### Instructions - This project
5. Create a directory for your docker project (I named mine docker_proj)
6. In that directory, create a file called docker-compose.yml
7. Put the text from the following [link](https://github.com/fosamil0x/SYS-265-SP25/commit/15831ae94eea83634b38df5cce22ccf5d9ff7e6b) in that file. 
8. Still in that directory, run docker compose up -d
9. There you go! You can now access traefik by going to localhost:8080, IPADDRESS:8080, or HOSTNAME:8080 on another machine depending on networking and hostname configurations..
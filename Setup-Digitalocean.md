For deployment, we use [Digital Ocean](https://digitalocean.com/), an cloud infrastructure provider.

1. Set up a Droplet with Docker support (2 GB Memory / 50 GB Disk / AMS3 - Docker 19.03.12 on Ubuntu 20.04)
2. Initialise the Docker Swarm: `docker swarm init --advertise-addr <ip_addr>`.

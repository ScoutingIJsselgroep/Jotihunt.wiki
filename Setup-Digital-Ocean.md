For deployment, we use [Digital Ocean](https://digitalocean.com/), an cloud infrastructure provider.

1. Set up a Droplet with Docker support (2 GB Memory / 50 GB Disk / AMS3 - Docker 19.03.12 on Ubuntu 20.04)
2. Login to the server using SSH.
2. Initialise the Docker Swarm: `docker swarm init --advertise-addr <ip_addr>`.
3. Add SSH public key to the SSH authorized keys: 
```
echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDNMfMJO+EzvwR1mBd5fONPi3xiLFAg4OL+rbFTUdc4HGxA91uohyBdTu81Gvaf73aRfe5RRhEAy5vaAlYdtrqm4dbb1XCiN4IPtZsw+JBliZVp4R25etWHKV4cLG1MrhtfCYJwP2NMRFtYp6vpaqy8kb2+aO++9gFSwfGPaunZ+Qb/YQAIoFoxl0/JkGuNAzpCS+otLpAoF2lh4CX8Yim1EKs/aRjCWgrcmZ+Ijm2J+W+u4IzKZ16Kf3TD8fGqqa7JfMbNbDqIbPGpJoHvD8cDt9K5R3/66eaue0M1DVegnKFV6TQn0uDUmoPE8MngttfqDc9aOohE28pIA4mgcP8I/+yDcI3g6Ws57FQzuzS+ZI7ouh/z7PE6U4xSqk8e1YjQo71sCjTI6b77Qnt/Y9eQhXopmLfD+Gl8tlzKDwM5kfWXfTyz563FSIqTjddCUoq35aOcjggB71mGlqIk3CiNgJ09xce7EKSoMHviBv/c4GElq+9u7QfI8RkY3vJtjq3BSSjogUD1GKtDPNf9XTAOqzW9RrMcWKhLvPxFDsfzcRMlyct6Cf4r6N9h1obym7k9KvVqMeHZhXALgeQ2kfEKn6QFT8YFlxV3H/TfernR+M9b2D/O965mk24pGLIEJI9/Tnp84RWVdA8V2Jfh1sczco29ttj6GnL6JCztmjYFbw==" | ssh b@B 'cat >> .ssh/authorized_keys'
```
4. Add secrets `GL_SSH_PORT` (default: 22) and `GL_SSH_HOST` (droplets ip address) to the [repositories secret](https://github.com/ScoutingIJsselgroep/Jotihunt/settings/secrets/actions).


## Seed the database
In order to initialise the database, the database must be seeded.

1. Sign in to the server using SSH. 
2. Get the id of the Jotihunt container by typing `docker ps | grep tristandb/jotihunt`
```
9b14fe490471   tristandb/jotihunt:latest   "docker-entrypoint.s…"   3 minutes ago   Up 2 minutes (healthy)   3000/tcp              jotihunt_production_jotihunt.1.o8i9veean1xk8crc2sphyrq2e
```
3. Sign in to the container using `docker exec -it 9b14fe490471 bash`, and type `npx sequelize-cli db:seed:all --config server/config/config.js` to seed the database.
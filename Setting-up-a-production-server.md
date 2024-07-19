# Install dependencies

Dependencies are:
* git
* docker
* docker-compose


# Setup and build

Clone the repo

```bash
git clone --depth=1 https://github.com/itzgoldenleonard/bullseyegolf-server /opt/bullseyegolf
```

Build the docker image

```bash
cd /opt/bullseyegolf
docker-compose build
```

You can now test it with `docker-compose up`

*Note: In case you want to set up bullseyegolf light alongside the api server you need to obtain the bullseyegolf light docker image. The instructions for building it can be found in the [bullseyegolf light readme](https://github.com/itzgoldenleonard/bullseyegolf-frontend-light). Then instead of using the regular docker compose file, you should use the compose file named `docker-compose-lighttpd.yml`*

# Updating

To update run the following commands in the installation directory

```bash
git pull
docker-compose build
```

Now restart the service *If you followed this whole guide you can use `systemctl restart bullseyegolf-server`*

# Obtaining a certificate

You need a certificate. The easiest way to get one is by using lets encrypt. The fullchain certificate needs to be linked to `nginx/certs`

# Running on startup

Run these commands (as root)

```
ln bullseyegolf-server.service /etc/systemd/system/bullseyegolf-server.service
systemctl enable bullseyegolf-server
```
# Install dependencies

Dependencies are:
* docker
* docker-compose


# Setup and build

Clone the repo

```bash
git clone --depth=1 https://github.com/itzgoldenleonard/bullseyegolf-server
```

Build the docker image

```bash
cd bullseyegolf-server
docker-compose build
```

You can now test it with `docker-compose up`

## Configuration (optional)


# Updating

To update run the following commands

```bash
git pull
docker-compose build
```

# Running on startup
# Install dependencies

* python3
* docker
* docker-compose

```sh
sudo dnf install docker docker-compose
usermod -aG $USER docker
reboot
```

# Setting up

Clone the repo

```
git clone https://github.com/itzgoldenleonard/bullseyegolf-server && cd bullseyegolf-server
```

Go into testing mode with the `test_mode.sh` script to change out the docker config files, allowing you to make changes to the code without rebuilding the image every time. But remember to go back with the `production_mode.sh` script before committing.

Build the testing image and start it up
```
docker-compose build
docker-compose up
```
# Install dependencies

* python3
* docker
* docker-compose

```sh
sudo dnf install docker docker-compose
usermod -aG $USER docker
reboot
```

*Note: I've had permission issues with moby-engine, it's probably best to use the official docker-ce engine for development. If you've previously used moby-engine you have to delete the containers made with it using `docker container prune && docker system prune`*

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

# Creating a self signed certificate

The proxy won't start without a certificate. You could get one from a real CA, but for development it's easier to self sign one and manually trust it with whatever devices you use for testing. 

The certificates go in `nginx/certs` by default. Use these commands to generate them

```
openssl genrsa > privkey.pem
openssl req -new -x509 -addext "subjectAltName = IP:127.0.0.1,IP:<your local ip>" -key privkey.pem > fullchain.pem
```

## Trusting the certificate system wide (optional)

Usually you can trust the certificate or disable certificate checking with the program you're using to test. But some programs like node.js require the certificate to be trusted by your os. This is how to do that on fedora based systems (CentOS, RHEL etc.)

```
openssl x509 -outform der -in fullchain.pem -out bullseyegolf.crt
sudo mv bullseyegolf.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust extract
```
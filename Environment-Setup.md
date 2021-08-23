# Environment setup guide
This document outlines the necessary steps to take if you wish to develop or run the application from the source code locally. If you see some of these steps to be out of date, please take care to make a PR to update this file.

## ENV values substitution
Setup the .env file in your local environment to be used for env vars substitution:
```bash
# Copy the sample config
cp .env.default .env
# Adjust it as needed. Most likely, defaults are allright
vim .env
```

This is necessary to ensure that your local development version of the app points at the correct API. 

## Common dependencies
In order to run any of the components of the application, one has to install the following software:
1. ```docker (min version: v10.20.2)```
2. ```docker-compose (min version: v1.29.2)```

The best way to install docker is by following the setup guide of the [docker docs page](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository). You will have to pick your Linux distro to follow the guide yourself.

The only caveat is that you will have to find the appropriate version of Ubuntu, your Linux machine is based on to put it into the
```
/etc/apt/sources.list.d/docker.list
```

E.g. for ```Elementary OS Hera```, which is based on ```Ubuntu LTS 18.04```, one must manually replace the codename of the OS in that list with ```Bionic```.


The best way to install docker-compose is through the releases page of the project's GitHub. One could use the following script:

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```
After the installation of these packages, check if they work by invoking the following command in your shell:
```bash
docker --version
docker-compose --version
```

## Frontend
As of right now, there are no specific requirements to run or develop for the frontend, except for an IDE/TextEditor of your choosing.

To run the app, run in the client directory:
```bash
# Runs the app in a container, accessible on https://localhost:3001
docker-compose up -d --build
```

To stop it, use:
```bash
docker-compose stop
```

If for whatever reason, the certificate errors bother you, you can create a cert file to use:

https://www.freecodecamp.org/news/how-to-set-up-https-locally-with-create-react-app/

## Backend
TBD


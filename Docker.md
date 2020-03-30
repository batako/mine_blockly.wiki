# When Mac

## STEP.1 Install Docker

[Docker Desktop for Mac - Docker Hub](https://hub.docker.com/editions/community/docker-ce-desktop-mac)

## STEP.2 Get source

Clone or download to get the source.

[batako/mine_blockly: Let's enjoy programming with Blockly and Minetest! :)](https://github.com/batako/mine_blockly)

## STEP.3 Copy docker-compose.yml

Rename one of the following to `docker-compose.yml`.
* docker-compose.develop.yml
* docker-compose.reviewer.yml

> Warning: It is recommended to exclude android from `docker-compose.yml` because the build environment of android app build is very likely to fail.

## STEP.4 Run mine_blockly on Docker

Execute the following command in the root of the source.

```
$ docker-compose up -d
```

# When Windows 10 Pro

## Warning:
> "Windows 10 Home" is not able to install Docker.
> You will need to build your environment on a virtual machine.
> Please refer to the Vagrant page to build your environment.

[Vagrant · batako/mine_blockly Wiki](https://github.com/batako/mine_blockly/wiki/Vagrant)

## STEP.1 Install Docker

[Install Docker Desktop on Windows | Docker Documentation](https://docs.docker.com/docker-for-windows/install/#install-docker-desktop-for-windows-desktop-app)

## STEP.2 Install Docker-Compose

[Install Docker Compose | Docker Documentation](https://docs.docker.com/compose/install/#install-compose)

## STEP.3 Get source

Clone or download to get the source.

[batako/mine_blockly: Let's enjoy programming with Blockly and Minetest! :)](https://github.com/batako/mine_blockly)

## STEP.4 Copy docker-compose.yml

Rename one of the following to `docker-compose.yml`.
* docker-compose.develop.yml
* docker-compose.reviewer.yml

> Warning: It is recommended to exclude android from `docker-compose.yml` because the build environment of android app build is very likely to fail.

## STEP.5 Run mine_blockly on Docker

Execute the following command in the root of the source.

```
$ docker-compose up -d
```
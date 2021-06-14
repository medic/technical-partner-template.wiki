## About this Module
This module focuses on setting up a local environment to configure and test CHT applications. This will include setting up the necessary tools to download and run the CHT public docker image as well as a command-line interface tool to manage and configure CHT apps.

## Objectives
At the end of the session, participants and teams should be able to:
* install docker on your local environment and create a local instance of CHT that is persistent
* install Medic Project Configurer and its dependencies and get it running on command-line

#### Expected Outcomes
* A login page to Medic webapp on localhost
![login-page](https://github.com/medic/cht-docs/blob/master/content/en/apps/tutorials/local-setup/medic-login.png)
* Upload app settings file to local Medic webapp
![actions-completed](https://github.com/medic/cht-docs/blob/master/content/en/apps/tutorials/local-setup/all-actions-completed.png)

## Topics 
1. Docker
    - Installing Docker
    - Using Docker-Compose
2. Medic Project Configurer
    - Installing medic-conf
    - Using medic-conf

## Facilitator’s guides/decks
1. [Training deck](https://docs.google.com/presentation/d/1p7dhIiQP32expvKzwyIh49bmJWEMlsry2-WfSKKFtuc/edit)
2. Docker
    - [Core Framework guide](https://docs.communityhealthtoolkit.org/core/guides/docker-setup/)
    - [Local Setup tutorial](https://docs.communityhealthtoolkit.org/apps/tutorials/local-setup/)
3. Medic Project Configurer
    - [Medic Project Configurer README.md](https://github.com/medic/medic-conf/blob/master/README.md)

## Resource links
#### Ubuntu
* Docker Engine - Community for Ubuntu: https://docs.docker.com/install/linux/docker-ce/ubuntu/
* Docker Compose: https://docs.docker.com/compose/install/

#### Mac OSX
* Docker for Mac: https://docs.docker.com/docker-for-mac/install/

#### Windows
* Docker for Windows: https://docs.docker.com/docker-for-windows/
* Docker Toolbox: https://github.com/docker/toolbox/releases

#### Medic Project Configurer
* Repository: https://github.com/medic/medic-conf
* npm package: https://www.npmjs.com/package/medic-conf

## Tasks
Set up a local Docker environment and medic-conf by following this tutorial:
* [CHT Local Environment Setup](https://docs.communityhealthtoolkit.org/apps/tutorials/local-setup/)

### Before the session:
* Download docker for your operating system
* Install nodejs and npm

### After the session:
* Familiarize yourself with more medic-conf commands

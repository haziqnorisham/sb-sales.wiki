## Deploying to ubuntu server 20.04 (python 3.8.10)
1. Clone the repo.

`git clone https://github.com/haziqnorisham/sb-sales.git`

2. In the project directory, install python requirements.

`pip3 install -r requirements.txt`

3. Start the server.

`python3 server.py`

## Deploying using Docker (Prefered)
### Prerequisite
1. Install Docker. (see https://docs.docker.com/engine/install/)

2. Install Docker-Compose. (see https://docs.docker.com/compose/install/)

3. Install NGINX Proxy Manager. (see https://nginxproxymanager.com/guide/)

### Creating docker image

1. Clone the repo.

`git clone https://github.com/haziqnorisham/sb-sales.git`

2. Navigate into the repo.

`cd sb-sales`

3. Create a docker image from the Dockerfile.

`docker build -t sb-sales-image .`

4. Check that the image is successfully created.

`docker image ls`

![image successfully created](https://i.ibb.co/k5c8Vdw/Capture.png)

5. Start a new container using the image.

`docker run -dit --expose 8080 -p 8080:80 -v ~/sb-sales:/flask_app -it --name sb-sales-container sb-sales-image`

6. Installation Complete!

### Useful commands

* Stop the container.

`docker stop sb-sales-container`

* Start the container.

`docker start sb-sales-container`

* Restart the container.

`docker restart sb-sales-container`

* See all container details.

`docker ps -a`
## Quickstart: MeshSense with a Single Docker Command

### Prerequisites

- **Raspberry Pi 3/4/5 running Raspberry Pi OS 64-bit (Bookworm or newer)**
- **Internet connection**
- **Docker and Docker Compose installed**

### Install Docker & Docker Compose

You can **use the provided [`install-docker.sh`](https://github.com/roperscrossroads/meshsense-docker-arm64/blob/main/install-docker.sh) script**

```
sudo apt update
sudo apt install -y wget
wget https://github.com/roperscrossroads/meshsense-docker-arm64/raw/main/install-docker.sh
chmod +x install-docker.sh
./install-docker.sh
newgrp docker
```

**You can launch MeshSense on your Raspberry Pi using the pre-built Docker image with the following command.**

Be sure to replace `changeme` with a secure access key before running!

```

docker run --name meshsense \
-p 5920:5920 \
-e PORT=5920 \
-e HOST=0.0.0.0 \
-e ACCESS_KEY=changeme \
-e DISPLAY=:99 \
--cap-add NET_ADMIN \
-v meshsense-data:/home/mesh/.meshsense \
-v /run/dbus:/run/dbus:ro \
--restart unless-stopped \
--user 1000:1000 \
--label project=meshsense \
ghcr.io/roperscrossroads/meshsense-docker-arm64:main

```

It will be accessible at http://board-ip:5920/

## Notes

- See [`README.md`](https://github.com/roperscrossroads/meshsense-docker-arm64/blob/main/README.md) for info on how to pair bluetooth devices.
- Tested on RPI3 and RPI4, should work on RPI5.
- RPI3 internal bluetooth might not be reliable.

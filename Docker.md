This page covers the usage of Video2X's Docker image.

## Prerequisites

Only Nvidia GPUs are supported at this time. The host must have driver version 440, uniform with which that is inside of the Docker container.

The host must have package `nvidia-container-toolkit` installed. The variable `distribution` is simply our Linux distribution + version ID, such as `debian10`. If your distribution is not "supported" (e.g., Kali), you can change it manually.

```shell
# Add the package repositories
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit nvidia-container-runtime
sudo systemctl restart docker
```

## Pulling Docker Image

```shell
docker pull k4yt3x/video2x
```

## Creating and Running Docker Container

```shell
docker run -it --gpus all -v /dev/dri:/dev/dri -v $PWD:/host k4yt3x/video2x -c python3.py /video2x/src/video2x.py -c video2x_linux.yaml -d waifu2x_converter_cpp -i input.mp4 -o output.mp4
```

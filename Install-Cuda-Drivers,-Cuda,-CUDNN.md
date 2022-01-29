# Install GPU driver and cuda 11.5.1
## Install prereq packages
sudo apt-get update

sudo apt-get install build-essential dkms

## Download and install package

1. 11.5.1 refers to the CUDA version, here 11.5 update 1
1. 495 refers to the NVIDIA device driver version

```sh
wget https://developer.download.nvidia.com/compute/cuda/11.5.1/local_installers/cuda_11.5.1_495.29.05_linux.run
```

sudo chmod +x cuda_11.5.1_495.29.05_linux.run

sudo ./cuda_11.5.1_495.29.05_linux.run

## Add to PATH and LD_LIBRARY

export PATH=/usr/local/cuda-11.5/bin${PATH:+:${PATH}}

export LD_LIBRARY_PATH=/usr/local/cuda-11.5/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}

## enable nvidia gpu persistence
tar -jxvf /usr/share/doc/NVIDIA_GLX-1.0/samples/nvidia-persistenced-init.tar.bz2

sudo ./nvidia-persistenced-init/install.sh
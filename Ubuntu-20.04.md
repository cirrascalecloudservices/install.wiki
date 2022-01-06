# overview

1. installs to smallest disk
1. cloud-init user-data must be #cloud-config yaml
   1. (cirrascale ubuntu 20.04 cloud-init user-data does not support arbitrary shell scripts)
1. pre-configures nvidia apt repo

# install nvidia

```sh
sudo apt install nvidia-cuda-toolkit
sudo apt install nvidia-driver-470-server
```

1. https://linuxconfig.org/how-to-install-cuda-on-ubuntu-20-04-focal-fossa-linux
1. https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-20-04-focal-fossa-linux
1. https://askubuntu.com/questions/830983/how-to-winstall-nvidia-drivers-to-use-cuda-without-also-installing-x11/922445#922445
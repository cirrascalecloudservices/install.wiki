This page documents Cirrascale's Ubuntu 20.04 image support.

# Overview

1. uses ubuntu autoinstall https://ubuntu.com/server/docs/install/autoinstall
1. installs to smallest disk
1. default user "cirrascale" password-less sudo
1. cloud-init user-data must be #cloud-config yaml
   1. https://cloudinit.readthedocs.io/en/latest/topics/examples.html
   1. (cirrascale ubuntu 20.04 cloud-init user-data does not support arbitrary #!x-shellscript shell scripts)
1. pre-configures nvidia apt repo (TODO MAY NOT NEED TODO THIS)

# Install NVIDIA on host

1. https://developer.nvidia.com/cuda-toolkit-archive
   1. do the "deb (local)" install!! it does a pinned, unattended install
   1. need to reboot after install

```sh
sudo apt install cuda-drivers
#sudo apt install nvidia-cuda-toolkit
```

1. https://linuxconfig.org/how-to-install-cuda-on-ubuntu-20-04-focal-fossa-linux
1. https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-20-04-focal-fossa-linux
1. https://ubuntu.com/tutorials/gpu-data-processing-inside-lxd#3-install-proprietary-nvidia-drivers
1. https://askubuntu.com/questions/830983/how-to-winstall-nvidia-drivers-to-use-cuda-without-also-installing-x11/922445#922445

# Appendix

## honored/supported config from Maps "Edit Server" page

1. name/node_name
1. networks
1. nameservers
1. system password
1. master public ssh key
1. cloud-init script (must be #cloud-config yaml)
1. supported OS ("Ubuntu Focal")
1. net config (bonded-aggregated)

## not honored/not supported config from Maps "Edit Server" page

1. gpus/nvidia driver/nvidia cuda/nvidia cudnn
1. nas share/nas address
1. extra drive/extra drive part/extra drive mount
1. show monitoring
1. swap off

Welcome to the install wiki!

```
sudo sh -c "$(curl -s https://raw.githubusercontent.com/cirrascalecloudservices/install/main/install-cuda.sh)"
```

# CUDA releases

<pre>
apt list cuda-toolkit-
</pre>
and then press tab

reference: https://developer.nvidia.com/cuda-toolkit-archive

# CUDA DRIVER releases

<pre>
apt list cuda-drivers-
</pre>
and then press tab

# CUDNN releases

<pre>
apt list libcudnn8 -a | col2
</pre>

reference: https://developer.download.nvidia.com/compute/redist/cudnn

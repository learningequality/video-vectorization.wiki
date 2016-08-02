This is for those that would like to take advantage of OpenCV's [GPU Module](http://docs.opencv.org/2.4/modules/gpu/doc/introduction.html) and make use of [CUDA](http://opencv.org/platforms/cuda.html) to increase performance.

### Notes
Note that the following setup is dependent on our specific OS (Ubuntu 14.04) and Video Card (NVIDIA 980 ti)

### Install drivers.
* Add NVIDIA drivers PPA `sudo add-apt-repository ppa:graphics-drivers/ppa` and install the appropriate one, currently version 367.27.
* Install the [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) by following the [CUDA Quick Start Guide](http://developer.download.nvidia.com/compute/cuda/7.5/Prod/docs/sidebar/CUDA_Quick_Start_Guide.pdf). TLDR:
    1. Install the the CUDA toolkit by using the appropriate installer, deb in our case. `sudo dpkg --install cuda-repo-<distro>-<version>.<architecture>.deb`
    2. Update apt-get cache `sudo apt-get update`
    3. Install CUDA `sudo apt-get install cuda`
    4. Reboot.
    5. Modify the PATH and LD_LIBRARY_PATH BY running the following commands:
        * `export PATH=/usr/local/cuda-7.5/bin:$PATH`
        * `export LD_LIBRARY_PATH=/usr/local/cuda-7.5/lib64:$LD_LIBRARY_PATH`
    6. Test that the everything installed correctly by [compiling an example](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/#compiling-examples).
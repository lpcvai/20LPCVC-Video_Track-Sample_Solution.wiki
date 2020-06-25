# Utilizing the 64 bit CPU

The [CPU](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/) of Raspberry pi 3b+ is quad-core A53 (ARMv8) 64-bit @ 1.4GHz with **hardware Float point support**. By default, the Raspbian native OS only has 32-bit. Our sample testing results show that 64 bit OS will run almost **3** times faster than 32-bit OS. 64-bit ARM are also common is modern mobile devices. 

| Name        | mp4 (45s) @ 1920 X 1080 | mp4 (45s) @ 1920 X 1080 |
| ------------- |:-------------:| :-----:|
| FPS(frame/sec)      | 2 | 2 |
| Architecture      | aarch64   |  armv7l (32bit) |
| Total Running Time (seconds) |  **804.593**     |  2178.9579 |

Thus, we strongly recommend our participants to replace their OS on pi. **However, this is not necessary since your solution submission algorithm would not be affected by different OS.**

## Replacing the Operating Systems to Fedora (64-bit) 
### _(Note: You can download any other Linux distribution of your own preference, unless you want to do the optional cross-compiling for some packages that takes very long to compile on pi)_

1. Download the 64 bit Fedora minimal image from [official website](https://fedoraproject.org/wiki/Architectures/ARM/Raspberry_Pi#aarch64_supported_images_for_Raspberry_Pi_3) to a desktop/laptop. 

2. Replace the SD card or format the SD card.
Make sure you backup the important files on the old OS somewhere else. 

3. Extract the image file and write up the boot OS to the SD card. 
Follow the instructions [here](https://fedoraproject.org/wiki/Architectures/ARM/Raspberry_Pi#Preparing_the_SD_card) according to your desktop/laptop. 

4. The new boot OS will only takes 4-5 GB which only lefts less than 1GB for you to configure the packages. To expand the unallocated flash memory, you can use **gparted** (only available on Linux) to expand to your needs.  

5. Boot up the pi. For Fedora, wait and follow the instructions pop up on terminal for setting up account (this will only happen for the first boot up, make sure you create 1 superuser account). Log in as user. 

7. (Optional) Increase swapfile for building numpy & pytorch. If you are `pip install numpy` or build opencv/pytorch on pi, it will use more than 2GB of memory, so the swapfile memory is nessary. Default fedora will use 400MB in your SD card as swapfile. One example to create swapfile quickly: [here](https://askubuntu.com/a/796997). Using swapfile will cause more I/O actions to your SD card, which will flush out the card's write cycle faster. We recommend to remove the additional swapfile once done compiling.

6. Update and download the dependencies 

    1. `sudo dnf update`
    2. Install the necessary packages: 

    `sudo dnf install git cmake ninja-build distcc python3-virtualenv python3-devel python3-opencv gstreamer1-plugins-base gstreamer1-plugins-good gstreamer1 streamer1-devel gstreamer1-libav gstreamer1-plugins-base-devel`

    3. Create python virtual environment with opencv. activate the venv (recommended)
    ```bash
    python -m venv --system-site-packages venv-pytorch
    . venv/bin/activate(.fish/.csh)
    pip install numpy  # If you have not installed numpy
    ```

7. Download the 64-bit precompiled pytorch wheel from our [github repo](https://github.com/lpcvai/20LPCVC-Video_Track-Sample_Solution/blob/master/torch-1.6.0a0%2B503be4e-cp38-cp38-linux_aarch64.whl) and install. (This only supports Python3.8)
```bash
curl -LJO https://github.com/lpcvai/20LPCVC-Video_Track-Sample_Solution/raw/master/torch-1.6.0a0%2B503be4e-cp38-cp38-linux_aarch64.whl

pip install torch-1.6.0a0%2B503be4e-cp38-cp38-linux_aarch64.whl
```

More recent PyTorch builds that the one used by our sample solution were released by Facebook directly. They are built daily and can be downloaded [here](https://status.openlabtesting.org/builds/builds?project=pytorch%2Fpytorch&job_name=pytorch-arm64-build-daily-master-py38).

## (Optional) Cross-compiling use DISTCC -- Thanks for help from [David Reiss](https://gist.github.com/dreiss)@Facebook

Since some packages on Linux does not have native aarch64/arm64 support (e.g., Pytorch and TorchVision), which means you have to build yourself. For pytorch builds on pi may take about 20+ hours, but with distcc cross-compiling with 10 threads CPU it takes less than 60 minutes. 

Although we do provide a precompiled wheel for pytorch, for those who have build pytorch, torchvision, opencv or similar, we would recommend to use distcc server from your host (high performance machine) to cross-compile for client (raspberry-pi). ARM Toolchain is OK for opencv, but may not be possible for pytorch as It involves additional modifications for `cmakelists.txt` for all build dependencies. 

From our compiling process, the cross-compiling for pytorch works **only for Fedora host and Fedora client**. Ubunbu always fails to find header files even we anchor the correct file path in `cmake` command. 

The easiest way to install a new Fedora is using VirtualBox. Note that you can configure the settings for VM to allow it to fully utlize the high performance cpu. To enable the ssh, you might need to change in network routing type to `Bridge` to give the vm instance a standalone ip address for ssh access. 

Only clang will automatically send the correct arch parameter thourgh distcc.

#### Pytorch cross-compile example

* Install necessary packages on the Host machine:
```bash
sudo dnf update 
sudo dnf install cmake clang ninja-build distcc distcc-server unzip python3-devel
```
* Install necessary Packages on the Pi: 
```bash
sudo dnf update 
sudo dnf install cmake clang ninja-build distcc
```
* Make symlink for distcc to clang on Pi:
```bash
mkdir ~/distcc-symlinks
mkdir -p ~/distcc-symlinks && ln -s `which distcc` ~/distcc-symlinks/clang
mkdir -p ~/distcc-symlinks && ln -s `which distcc` ~/distcc-symlinks/clang++ # Run the last 2 lines with bash
```
* Make sure you have numpy on before building pytorch
```bash
pip install wheel pyyaml numpy
``` 
* Download github repo
```bash 
git clone https://github.com/pytorch/pytorch
cd pytorch
git submodule update --init --recursive
```
* Run distcc server on host. Only the --daemon arg is **really** necessary.
```bash
distccd --verbose --log-stderr --daemon --no-detach --allow 127.0.0.1
```

* Establish tunnel between Pi and server.  Run *one* of these commands.
```bash
ssh -R3632:localhost:3632 rasppi  # Server-to-Pi, run on Server
ssh -L3632:localhost:3632 server  # Pi-to-Server, run on Pi
```

* Build PyTorch on the Pi
```bash
time env PATH="$HOME/distcc-symlinks:$PATH" DISTCC_VERBOSE=1 DISTCC_LOG=/tmp/distcc.log DISTCC_FALLBACK=0 DISTCC_BACKOFF_PERIOD=0 DISTCC_HOSTS='127.0.0.1' MAX_JOBS=8 CC=clang CXX=clang++ USE_DISTRIBUTED=0 BUILD_BINARY=1 BUILD_TEST=0 python setup.py develop 

python setup.py bdist_wheel # Generate wheel

# Time command will show the total run title for the compiling process
# DISTCC_VERBOSE and DISTCC_LOG are optional.
# DISTCC_BACKOFF_PERIOD is important because some commands are expected to fail during CMake setup.
# Make sure to use 127.0.0.1 and not "localhost".
# Can try making it 127.0.0.1,lzo to use compression.
```


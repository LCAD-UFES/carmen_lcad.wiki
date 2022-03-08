Carmen-LCAD has integrated support for the [Zed Stereo Camera](https://www.stereolabs.com/zed/). To utilize it, you will need to download the Zed camera sdk. The last version used was [3.6 click here to got to the download page](the https://www.stereolabs.com/developers/release/3.6/)
We are using the cuda 10.0 version
CUDA 10.0

    ZED SDK for Ubuntu 18 - Zed SDK 3.6.5

After you download the '.run' file for linux, navigate to the folder where it's located and simply run the following commands to install:

```
sudo chmod +x ZED_SDK_Ubuntu18_cuda10.0_v3.6.5.run
./ZED_SDK_Ubuntu18_cuda10.0_v3.6.5.run
```
In the case an error occur related to `libodbc.so.1: cannot open shared object file: No such file or directory`, simply download the following package and try again:
```
 sudo apt-get install libodbc1 
```
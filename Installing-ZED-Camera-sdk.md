Carmen-LCAD has integrated support for the [Zed Stereo Camera](https://www.stereolabs.com/zed/). To utilize it, you will need to download the Zed camera sdk, specifically the version 1.0.0 of the sdk, that you can find [here](https://www.stereolabs.com/developers/release/1.0.0/). This version requires CUDA 7.5 and OpenCV 3.1 to work.

After you download the '.run' file for linux, navigate to the folder where it's located and simply run the following commands to install:

```
sudo chmod +x ZED_SDK_Linux_x86_64_v1.0.0_CUDA75.run
./ZED_SDK_Linux_x86_64_v1.0.0_CUDA75.run
```
In the case an error occur related to `libodbc.so.1: cannot open shared object file: No such file or directory`, simply download the following package and try again:
```
 sudo apt-get install libodbc1 
```
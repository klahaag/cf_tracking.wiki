# Build Tutorial
## Windows Build
Simple steps to run the trackers on Windows using Visual Studio 2013, cmake and OpenCV 3.0. It is assumed that a 64bit Windows is installed. If you use a 32bit Windows, update.

### Download and Install
#### OpenCV 3
* Download "OpenCV for Windows" from www.opencv.org.
* Execute the file. It is a self-extracting archive. Throughout this tutorial, `h:\opencv_3_0_rc1`
is used as install path for opencv:
![Extract](https://dl.dropboxusercontent.com/s/7fma27q55ujgf9e/opencv_extractor.png)
* Setup the required OpenCV Paths:
    * Right-click on Computer -> Properties -> Advanced System Settings -> Environment Variables
    * On the `System variables` scroll list, select `Path` and click `Edit`. **Be warned, if you screw up your environment variables, you can break your system!**:
Prepend:  `H:\opencv_3_0_rc1\opencv\build\x64\vc12\bin;`
![](https://dl.dropboxusercontent.com/s/1vdl8bootf8sz4n/env.png)

### Cmake
* Download cmake Windows Installer from http://www.cmake.org/
* Execute it. Install it anywhere on your system. Use default options for the rest of the dialogs.

## Linux Build
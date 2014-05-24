Ensure you are using Windows 7, Microsoft Visual Studio 2013 and GIT and make sure you have admin rights.

1. Download the OpenCV self-extracting archive from [here](https://sourceforge.net/projects/opencvlibrary/files/opencv-win/2.4.8/opencv-2.4.8.exe/download) and unpack it somewhere. Note that the used OpenCV version is 2.4.8.
2. Set the following system variables:  

        setx -m OPENCV_DIR D:\OpenCV\Build\x86\vc12  
        setx -m OPENCV_BUILD D:\OpenCV\Build
3. Clone the project:

        git clone https://github.com/FanatikPriest/orbicon.git
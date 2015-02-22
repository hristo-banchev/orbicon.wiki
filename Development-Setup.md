Ensure you are using Windows 7, Microsoft Visual Studio 2013 and GIT and make sure you have admin rights. Orbicon is 32-bit application.

1. Download the OpenCV self-extracting archive from [here](https://sourceforge.net/projects/opencvlibrary/files/opencv-win/2.4.8/opencv-2.4.8.exe/download) and unpack it somewhere. Note that the used OpenCV version is 2.4.8.
2. Download Qt and the Qt Visual Studio Add-In from [here](http://www.qt.io/download-open-source/) (you should browse through all downloads). You need the package that corresponds to your version of Windows and Visual Studio. Install Qt and then the Qt Add-In. Note that the used Qt version is 5.4.
2.1. In Visual Studio go to Qt5 -> Qt Options and add the path to your version (something like C:\Qt\Qt5.4.0\5.4\msvc2013).
3. Set the following system variables (replace the path to OpenCV with your path): 

        setx -m OPENCV_DIR D:\OpenCV\Build\x86\vc12  
        setx -m OPENCV_BUILD D:\OpenCV\Build
        setx -m QTDIR C:\Qt\Qt5.4.0\5.4\msvc2013
4. Clone the project:

        git clone https://github.com/FanatikPriest/orbicon.git
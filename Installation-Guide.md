**Configure AWS**
* Set up an EC2 instance, get key_pair and instance ip address
* Configure the security group of your ec2 instance so that its ip address can be accessed by the browser (http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html)

**SSH into the EC2 instance**
```
ssh -i PATH_TO_KEY_PAIR ec2-user@YOUR_EC2_IP_ADDRESS
```

**Clone the repository**
* Update the libraries on AWS
```
sudo yum update
sudo yum install git
```
* Clone the remote repository onto the instance. If you are using this ec2 instance for the first time, you'd have to follow these instructions (https://help.github.com/articles/generating-an-ssh-key/) to generate an Github SSH key first, after that:
```
git clone git@github.com:kw1jjang/CalVoD.git
```

**FTP Server library**
* Before installing the FTP server library, some other libraries might be installed:
```
sudo yum install gcc
sudo yum install libffi-devel
sudo easy_install pysendfile
```
* The library pyftpdlib can be found here: https://code.google.com/p/pyftpdlib/downloads/list, more information can be found here: https://pypi.python.org/pypi/pyftpdlib
* The best way to download pyftpdlib is through easy_install (must use version 1.4.0):  
```
sudo easy_install pyftpdlib==1.4.0
```

**FTP Backend**
* ftplib documentation: http://docs.python.org/library/ftplib.html
* Clone the smartftp github repo, and install:
```
git clone git@github.com:lenz/python-smartftp.git
cd python-smartftp
sudo python setup.py install
```
* This should be done sparingly. If anything, create the ftpclient class such that it inherits from ftplib functions, and overwrite those instead. We do not want to inherently change the inner workings of ftplib, as it is a general Python library. FTP data transfers set up passively, as client is most likely behind a NAT as well and will have public/private IP discrepancy.

**Metadata Reader**
* (Not applicable here) download Mediainfo from here: https://mediaarea.net/en/MediaInfo/Download, Make sure that you get the Command Line Interface (CLI) and not GUI. If using Ubuntu, can download with sudo apt-get mediainfo
* Follow this tutorial to manually install mediainfo: http://www.w3bootstrap.com/get-media-information-audio-video-files-mediainfo/#more-53
* Then install python wrapper:
```
sudo yum install python-devel
sudo easy_install pymediainfo
```
* If you get an error when you try to encode, chances are that you do not have lxml
```
sudo easy_install lxml
```
* If lxml does not install via easy_install, then you are missing dependencies
```
sudo yum install libxslt-devel
sudo yum install libxml2-devel
```
* If using apt-get, type in 
```
sudo apt-get install libxml2-dev
sudo apt-get install libxslt1-dev
```

**Erasure Coding**
* zfec 1.4.24 documentation: http://pypi.python.org/pypi/zfec
* Alternatively, you can install via easy_install
```
sudo easy_install zfec
```
* NOTE: jErasure can be used but zfec provides python APIs. Also, in terms of performance, it does well. (http://www.usenix.org/events/fast09/tech/full_papers/plank/plank.pdf)   
* Install Python 2.7 setuptools http://pypi.python.org/pypi/setuptools
* There are a few issues with running easy_install on Mac OS X with XCode 4 installed. Re-install Python 2.7 and setuptools in this case, and run
```
sudo ARCHFLAGS="-arch i386 -arch x86_64" easy_install zfec
```
* If problems happen on gcc (EC2)
```
sudo yum install gcc
```
* If no Python.h found (EC2): 
```
sudo yum install python-devel
```

**Video Handling (not needed for AWS?)**
* Best video manipulation library for python? (http://stackoverflow.com/questions/220866/best-video-manipulation-library-for-python)
* PyMedia (http://pymedia.org/tut/) is a Python library for accessing and manipulating media files. It makes audio and video playback/creation a snap for even a newcomer to programming. This tutorial aims to walk you through installing and using the PyMedia library. => Seems like not working on Mac
* pyffmpeg (http://code.google.com/p/pyffmpeg/) is a software package containing libraries and utilities for encoding, decoding and converting audio and video files. It includes libavcodec, a leading audio/video codec library that can work with most video and audio formats. This library generally uses its own codec. And thus it does not depend on your operating system installed libraries. Using FFmpeg and libavcodec you can develop applications that can parse and display video files and be sure they will work on most platform, including of course Linux, Macintosh, and Windows boxes.
* pyglet (http://www.pyglet.org/)     

**Implementation of Tracker**         
* Tracker is a web server. In order to implement this web server in python we use webpy (http://webpy.org). You must install the specific version of webpy here: https://github.com/webpy/webpy/tree/25a5417ce5e8dd684026f85f5b7648c69db37359
```
git clone https://github.com/webpy/webpy.git
cd webpy
git checkout 25a5417ce5
sudo python setup.py install
```

**Implementation of Video Player**       
Currently the video files we use in this system are .flv files.   
The VLC player is an appropriate player for this system, since it is capable of playing broken videos.  

Install the VLC player on your system.
MacOS : Install VLC. Copy VLC into VLC2. Do the following.
http://www.hackersgarage.com/vlc-is-not-supposed-to-be-run-as-root-sorry-solution.html
Then you can run VLC as a root.       

**Various Other Python packages needs to be installed**
```
sudo easy_install pyutil
sudo easy_install ec2-ssh
sudo yum install numpy
```

**Copy files into EC2**
```
scp -i PATH_TO_KEY_PAIR PATH_TO_LOCAL_FILE ec2-user@EC2_IP_ADDRESS:DESTINATION_PATH
```             

**VLC player**              
Install the VLC player in the system        
http://www.videolan.org/vlc/index.html          

Download and install the python bindings       
https://wiki.videolan.org/Python_bindings/             

**User Interface**       
Install the python Tkinter library             
```
apt-get install python-tk
```          

Install the python PIL library             
```
sudo apt-get build-dep python-imaging
sudo apt-get install libjpeg8 libjpeg62-dev libfreetype6 libfreetype6-dev
sudo pip install Pillow
```
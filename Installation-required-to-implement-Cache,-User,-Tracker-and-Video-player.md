**IMPLEMENTATION OF CACHE AND USER**         
In this system we use require additional libraries. Download the following:         

**FTP Server library**
* https://code.google.com/p/pyftpdlib/downloads/list
* Must use version 1.4.0
* sudo easy_install pyftpdlib==1.4.0        
https://pypi.python.org/pypi/pyftpdlib

**FTP Backend**
*  ftplib (http://docs.python.org/library/ftplib.html)
* Using smartftp version (https://github.com/lenz/python-smartftp)
*  To change FTP usage, change ftplib inside smartftp folder.
* Then run setup.py install.
* This should be done sparingly. If anything, create the ftpclient class such that it inherits from ftplib functions, and overwrite those instead. We do not want to inherently change the inner workings of ftplib, as it is a general Python library.
* FTP data transfers set up passively, as client is most likely behind a NAT as well and will have public/private IP discrepancy.

**Erasure Coding**
* zfec 1.4.24 (http://pypi.python.org/pypi/zfec)
* Hao used jErasure but I chose to use zfec because it provides python APIs. Also, in terms of performance, it does well. (http://www.usenix.org/events/fast09/tech/full_papers/plank/plank.pdf)
* Installed on Dropbox/P2PVideoShare/libarry/zfec-1.4.24
* Not installed on EC2 server (need to do this)
* Wrote test codes.
 * zfec-1.4.24/zfec/test_encode.py, test_decode.py : Run encode.py and then it will produce 40 coded chunks from 'diablo.flv'. Run decode.py and then it will choose randomly chosen 20 coded chunks and recover the original file.

**Video Handling**
* Best video manipulation library for python? (http://stackoverflow.com/questions/220866/best-video-manipulation-library-for-python)
* PyMedia (http://pymedia.org/tut/) is a Python library for accessing and manipulating media files. It makes audio and video playback/creation a snap for even a newcomer to programming. This tutorial aims to walk you through installing and using the PyMedia library. => Seems like not working on Mac
* pyffmpeg (http://code.google.com/p/pyffmpeg/) is a software package containing libraries and utilities for encoding, decoding and converting audio and video files. It includes libavcodec, a leading audio/video codec library that can work with most video and audio formats. This library generally uses its own codec. And thus it does not depend on your operating system installed libraries. Using FFmpeg and libavcodec you can develop applications that can parse and display video files and be sure they will work on most platform, including of course Linux, Macintosh, and Windows boxes.
* pyglet (http://www.pyglet.org/)     

**IMPLEMENTATION OF TRACKER**         
Tracker is a web server. In order to implement this web server in python we use webpy (http://webpy.org).

To install webpy: sudo pip install web.py     
   
**IMPLEMENTATION OF VIDEO PLAYER**       
Currently the video files we use in this system are .flv files.   
The VLC player is an appropriate player for this system, since it is capable of playing broken videos.  

Install the VLC player on your system.
MacOS : Install VLC. Copy VLC into VLC2. Do the following.
http://www.hackersgarage.com/vlc-is-not-supposed-to-be-run-as-root-sorry-solution.html
Then you can run VLC as a root.
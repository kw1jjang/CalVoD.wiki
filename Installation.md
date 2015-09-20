In this system we use require additional libraries. Download the following:   

**FTP Server library**
* https://code.google.com/p/pyftpdlib/downloads/list
* Must use version 1.4.0
* sudo easy_install pyftpdlib==1.4.0

**FTP Client library**
* https://github.com/lenz/python-smartftp

**Erasure Coding library**
* http://pypi.python.org/pypi/zfec
* Alternatively, you can run python's "easy_install zfec"
* * Install Python 2.7 setuptools http://pypi.python.org/pypi/setuptools
* * There are a few issues with running easy_install on Mac OS X with XCode 4 installed. Re-install Python 2.7 and setuptools in this case, and run
* * sudo ARCHFLAGS="-arch i386 -arch x86_64" easy_install zfec
* If problems happen on gcc (EC2): sudo yum install gcc
* If no Python.h found (EC2): sudo yum install python-devel
* Then sudo easy_install zfec will work.

**Various Python packages**
* sudo easy_install ec2-ssh
* sudo easy_install numpy

**SCP**
* scp -i <sshkey> <local-file-path> ec2-user@ec2-174-129-174-31.compute-1.amazonaws.com:.
* Substitute in EC2 instance's specified public IP

**SSH**
* ssh -i key2.pem ec2-user@ec2-174-129-174-31.compute-1.amazonaws.com
* Substitute in EC2 instance's specified public IP

**Git (SSH key install on EC2 servers)**
* https://help.github.com/articles/set-up-git
* git init
* git remote add origin git@github.com:yanlisa/P2PVideoShare.git
* git pull origin master
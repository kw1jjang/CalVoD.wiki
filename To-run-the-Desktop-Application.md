First we need to install the Tinter and PIL library.
apt-get install python-tk
sudo apt-get build-dep python-imaging
sudo apt-get install libjpeg8 libjpeg62-dev libfreetype6 libfreetype6-dev
sudo pip install Pillow

After installing the necessary libraries, run the tracker and server on the AWS. Make sure that the tracker_address.txt and development.ini have the correct tracker address.

Run python ui.py on the terminal.

The Home page is displayed, where you can input the username and password. This takes you to the cache settings page, where you can choose how much resources you are willing to allocate. Then, the list of available videos are displayed. Once you choose a movie, the VLC player pops up and the movie is played.
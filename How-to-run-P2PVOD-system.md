Before running the system, one has to encode videos.
* cd to directory that video files (*.flv) are in.
* python encode_new.py file-***.flv
* # of chunks will be determined by the average bitrate of file
* The encoded chunks will be stored in video-<videoname> directory

Running a tracker & a server & 3 caches
* ./run.sh

Running many users
* ./populate_users.sh (runs three copies of populate_users_video with different video arguments)

To kill all the processes
* ./kill_all.sh
* In each of kill_tracker, kill_server, kill_caches, kill_user, make sure that python process is capitalized or non-capitalized, depending on local installation of Python.
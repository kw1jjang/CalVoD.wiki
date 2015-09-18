**Step 1:**       
To encode the video files:            
1. Move to the directory where all the video files (*.flv) files are stored.         
2. Encode these files using the encode_new.py file-***.flv.(Note: The name of the video file must be 'file-<filename>' format.)           
3. The number of chunks of the video file is determined by th average bitrate of the file and the encoded chunks of the file are stored in video-<videoname> directory.         
             
**Step 2:**           
To run the tracker and server:             
1. Create a directory log           
2. Run the ./run.sh file in the terminal            
            
**Step 3:**          
To implement the caches and users:          
1. Open another tab on the terminal and run populate_cache.sh and cache.py               
2. Open another tab on the terminal and run populate_user.sh and user.py            
3. Select the video file that you want to watch.             
            
**Step 4:**               
To terminate the system:             
1. Run kill_all.sh         
(Note: In each of kill_tracker, kill_server, kill_caches, kill_user, make sure that python process is capitalized or non-capitalized, depending on local installation of Python.)            
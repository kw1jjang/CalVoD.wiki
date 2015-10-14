**Step 1:**       
To encode the video files:            
1. Move to the directory where all the video files (*.flv) (*.mkv) files are stored.         
2. Encode these files (Note: the video file must input as: "file-<filename>.ext"). The video name does not matter, but must be designated with the file- flag. 
<pre><code>python encode_new.py file-***.flv</code></pre>  
3. The number of chunks of the video file is determined by th average bitrate of the file and the encoded chunks of the file are stored in video-<videoname> directory.         
             
**Step 2:**
To run the tracker and server:             
1. Create a directory log.    
2. Run ./run.sh
<pre><code>./run.sh</code></pre>  
        
            
**Step 3:**          
To implement the caches and users:          
1. Open another tab on the terminal and run ./populate_cache.sh      
            <pre><code>./populate_cache.sh</code></pre>     2. Open another tab on the terminal and run ./populate_user.sh         
      <pre><code>./populate_user.sh</code></pre>     3. Select the video file that you want to watch.             
            
**Step 4:**               
To terminate the system:             
1. Run ./kill_all.sh    
         <pre><code>./kill_all.sh</code></pre>      (Note: In each of kill_tracker, kill_server, kill_caches, kill_user, make sure that python process is capitalized or non-capitalized, depending on local installation of Python.)     


**OVERVIEW**
* First when we run the ./run.sh file, it first removes the existing log.    
*  Then the populate_tracker.sh initiates the tracker. The tracker maintains a database. It reads and writes into the log files. The tracker registers or removes the users, caches, videos and servers in the database.     
* Before running the server we have to reset the server.    
* Then the populate_server.sh initiates the server. The server allows new client connection using FTP server. The server is registered with the tracker and the videos and registered with the tracker.   
* The populate_cache.sh creates a directory called caches and makes subdirectories numbered 1,2,3.. and cleans the directories before running cache.py.    
* The cache.py manages the cache-server, maintains an actual connection with the server and check if the cache is properly serving the user needs. Each cache has an handler that takes care of connection with that cache.   
* The populate_users.sh creates a directory called users and makes subdirectories numbered 1,2,3.. and cleans the directories before running user.py.    
* The user is asked to choose a video from a list of videos that he wants to watch. The user.py connects the user to the server. The caches are downloaded from the server and remaining video is downloaded from the server directly.    
* To terminate the system, run kill_all.sh .
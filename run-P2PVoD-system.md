# Setting up and Running the System
**Step 1: Encode new video files**                         
1. Change directory to the project directory, where all unencoded video files (*.flv) (*.mkv) are stored   
2. Encode the video with the following command   
<pre><code>python encode_new.py FILENAME.flv</code></pre>  
3. The number of chunks of the video file is determined by the average bitrate of the file and the encoded chunks of the file are stored in the FILENAME directory inside ./server   
4. Once the server is ran, the server will search the contents of the encoded videos located in the ./server file, and update the list of available videos given to the tracker.


**Step 2: Running the Tracker**                         
run the following command
<pre><code>python tracker.py port_number</code></pre>

This will run the tracker on your localhost of your machine at port port_number. By default, this is ran on port 8080. Alternatively, you can initialize the tracker on your public IP address via:
<pre><code>python tracker.py public port_number</code></pre>

This will fetch your public IP address, and run the tracker at the IP address specified on port port_number. In order for the tracker to properly run, a folder called log must be created. Note: if you are running the system on AWS, you will want to run the tracker via "python tracker.py port_number". AWS will make this website broadcast publicly for you.
<pre><code>mkdir log</code></pre>

This folder should be located in the same directory as tracker.py, and will contain information created during run time of the tracker. After running the tracker, it is best to reset the contents stored in the tracker via:
<pre><code>curl http://tracker_ip_address:port_number/req/RESET</code></pre>

Or by going to that url in your web browser. This will reset the known caches, servers, and users connected to the system. When starting the system, it is required that this is empty, otherwise users in the future will try to connect to caches and servers that are nonexistant.

**Step 3: Running the Server**

Next, change into the server directory and create a folder called "user_log". Then, run:
<pre><code>python ../server.py port_number</pre></code>

To run locally, or
<pre><code>python ../server.py public port_number</pre></code>

to run publically. The port_number of the server must be different from the port_number of the tracker.

**Alternative: to Steps 2 and 3**

In order to initialize the tracker and user, one is also able to run the command:

<pre><code>./run.sh</code></pre>
Doing this will perform the following: 1) create a ./log directory; 2) create ./users/user001 and ./caches/cache001 directories if not exist; 3) ./kill_all.sh 4) ./populate_tracker.sh 5) ./populate_server.sh

The script will then ask you where you would like the system to be ran.
       
**Step 4: Running the Caches**

Caches can connect to the system once a Tracker and a Server are running. To start a cache, go to (or create) a the folders:

./caches/cache_x/

Where cache_x can be any file name that you want. This is where the contents of the cache will be stored. Then go to this directory and run:

<pre><code>python ../../cache.py port_number public username password multiplier</code></pre>

To run publically, or

<pre><code>python ../../cache.py port_number 0.0.0.0 username password multiplier</code></pre>

For running locally.

If the username, password, and multiplier are not specified, then a cache will default to using username 'ryan' password '11111' and multiplier '1' for logging in to the tracker. To create an account, use your browser to visit the tracker and select sign up.

If you are running a cache on AWS, then go into the cache.py code near lines 817+818 and lines 842+843. Uncomment the top line and comment out the bottem line such that they are the following:

<pre><code>
 config = [sys.argv[1], '0.0.0.0', str(60000+int(sys.argv[1])), sys.argv[2], 15000000]
 #config = [sys.argv[1], sys.argv[2], str(60000+int(sys.argv[1])), sys.argv[2], 15000000]

</code></pre>

And

<pre><code>
 config = [sys.argv[1], '0.0.0.0', str(60000+int(sys.argv[1])), sys.argv[2], 15000000]
 #config = [sys.argv[1], sys.argv[2], str(60000+int(sys.argv[1])), sys.argv[2], 15000000]
</code></pre>


     
**Step 5 Running the Users**                         
1. Open another session, cd to ./caches/cache001, and run   
<pre><code>python ../../cache.py 1</code></pre>
2. Open another session, cd to ./users/user001, and run   
<pre><code>python ../../user_gui.py ../../development.ini</code></pre>
3. Select the video file that you want to watch
            
**Step 6: Terminating the System**                         
In order to close the system, all you need to do is close the processes. The cleanest way to do this, however, is to close all of the users first, followed by the caches, then the server, and finally the tracker (although it really does not matter). When a process is killed, that process will disconnect itself from the tracker.

**Special Notes for Running Across Multiple Machines**
In order for one machine to connect to another machine, only the address of the tracker must be known. Before running a cache or user, check the contents of the file tracker_address.txt. This file should contain the tracker ip address. It should be in the form of:

<pre><code>
http://ip_address:port/req/ for IPv4
http://[ip_address]:port/req/ for IPv6
</code></pre>
When running the tracker, the contents of this file are updated automatically. The tracker and server must be located on the same machine in order for the system to properly run.

If you are unsure of what it is supposed to be, just look at the contents of tracker_address.txt of the   computer that is running the tracker.

When running a user, make sure that the tracker address inside of development.ini matches the address of the tracker
4. Run the user:
<pre><code>python user_gui.py development.ini</code></pre>
Make sure that the tracker address inside of development.ini matches the address of the tracker that is found in tracker_address.txt. See step 5 for details.

Due to how IPv4 and IPv6 differs, IPv4 users cannot connect to caches or servers that are on IPv6. IPv6 caches and users can, however, connect to servers and caches that are on IPv4.

**OVERVIEW**
* First when we run the ./run.sh file, it first removes the existing log.    
*  Then the populate_tracker.sh initiates the tracker. The tracker maintains a database. It reads and writes into the log files. The tracker registers or removes the users, caches, videos and servers in the database.     
* Before running the server we have to reset the server.    
* Then the populate_server.sh initiates the server. The server allows new client connection using FTP server. The server is registered with the tracker and the videos and registered with the tracker.   
* The populate_cache.sh creates a directory called caches and makes subdirectories numbered 1,2,3.. and cleans the directories before running cache.py.    
* The cache.py manages the cache-server, maintains an actual connection with the server and check if the cache is properly serving the user needs. Each cache has an handler that takes care of connection with that cache.   
* The populate_users.sh creates a directory called users and makes subdirectories numbered 1,2,3.. and cleans the directories before running user.py.    
* The user is asked to choose a video from a list of videos that he wants to watch. The user.py connects the user to the server. The caches are downloaded from the server and remaining video is downloaded from the server directly.    
* To terminate the system, run kill_all.sh


# Run on Multiple Machine (publicly)
**Step 1:**           
To run a system as tracker
* Find out the ipv6 address of the system
* In the terminal 
<pre><code>python tracker.py (ip address) 8080</code></pre>
* An url is generated. Paste this in the browser to view the tracker

**Step 2:**     
To run a system as a server
* In another tab on the terminal, cd into server 
<pre><code>python server.py (ip address) 8081</code></pre>
* The server starts running

**Step 3**     
In the second machine,
* Make a file tracker_address.txt -  paste the tracker address in this file.
* Change the address of the tracker in the development.ini file.

**Step 4**     
Now the caches and users can be run the same way as mentioned in the How to run a P2PVoD system from both the systems.    
* To run the caches - cd to caches then cd to caches001
 <pre><code>python ../../cache.py </code></pre>
* Enter the port number, ipv6 address of the tracker and the size. Then the cache starts running.
* To run the users - cd to users then cd to user001
 <pre><code>python ../../user_gui.py ../../development.ini</code></pre>
* Select the video of choice. 
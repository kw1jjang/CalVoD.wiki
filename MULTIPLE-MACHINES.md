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
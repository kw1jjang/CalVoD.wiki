EXACT steps on how to run the system on my laptop:

1. Ensure that the black solid state drive is in one of the USB slots with a lightning bolt on it (USB 3.0).

2. Turn on the laptop by pressing the power button. Spam the F12 key until you enter the Bios (blue screen). You can see when to press F12 in the bottom right corner. Choose the 2nd option (lowercase ubuntu, NOT uppercase Ubuntu).

3. Type in my password, test1234 to enter ubuntu.

4. Press Ctrl + Alt + T Four times to bring up 4 terminals.

5. Type in cd Desktop/ryanP2PVoD/P2PVoD

6. By this point, google what is my ip address to ensure that it is stabalized onto ipv6. If it is not, it must be ran on localhost.

7. Type in: python tracker.py public 8080 (if public) python tracker.py 8080 (for localhost)

   *If possible run publically so that other computers can show the Data Visualization instead of splitting the laptop screen 50/50*

8. Next, use a 2nd terminal and enter the server folder.

9. Type in "xdg-open ." to open up the file explorer. You should see the list of videos and two text files. Delete the two text files.

10. Double click on the user_log folder, and delete all files in here (this is so that the python functions to return the most recent data have a minimum number of logs to parse through).

11. Close the file explorer.

12. Reset the tracker by going to the url. (for example localhost:8080/req/RESET).

    *Go to localhost:8080/req/CACHE_DATA_VIS and localhost:8080/req/CACHE_TO_USER_DATA*

13. From the server directory, run python ../server.py 8082 Once this is running, there should be 1 server, 0 caches, and 0 users registered to the tracker.

14. In the next Terminal, type in "xdg-open ." and double click on the caches folder.

15. Select all cache folders, right click, and say move to trash.

16. Repeat for the users folder.

17. Right click on the Trash at the bottom of the nav-bar on the left of the screen, and empty the trash. This process can take a while. This stores gigabytes of data.

18. From the /Desktop/ryanP2PVoD/P2PVoD directory, run ./populate_demo_cache.sh

19. Enter 1 and then enter 30.

20. Let all of the caches connect.

    ** 
MAKE SURE THAT THE URL IN DEVELOPMENT.INI IS CORRECT. IF IT IS IPV6, ENSURE THAT THE IPV6 ADDRESS IS SURROUNDED BY []. Fore example: http://[2607:f140:400:a00d:8554:82a7:1c3b:635e]:8080/req/ 
**

21. Run ./populate_demo_user.sh

22. Enter 1 and then enter 30.

23. Don't click or touch ANYTHING after this point. This is the bare maximum that my laptop can run by itself, and 20 minutes into running you will see that if you try to click something, it can take forever and freeze the entire screen for a couple of seconds.
===last updated on 4/28/2016 ===

useful AWS EC2 links:

https://aws.amazon.com/ec2/pricing/
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-ec2-config.html
https://aws.amazon.com/ec2/instance-types/
https://aws.amazon.com/ebs/pricing/

Assuming several instances have already been created, and cloned the master branch of this project

in the EC2 instance that is planning to run Tracker and Server:
change these 2 lines
```
public_address = server_address[0] #for local
#public_address = urllib2.urlopen('http://icanhazip.com').read().strip('\n') #for AWS
```
to
```
#public_address = server_address[0] #for local
public_address = urllib2.urlopen('http://icanhazip.com').read().strip('\n') #for AWS
```
This make sure that although the tracker and server runs locally on EC2 instance, their public ip is still accessible by the nodes from the internet


**Run tracker and server**
* in the instance that is planning to run tracker and server:
```
./run.sh
```
and type Enter twice (this will auto config and run them)


**Run cache**
* in the instance that is planning to run multiple caches:

* first change the tracker address in development.ini and tracker_address.txt using following command
```
python change_tracker_address.py SERVER_ADDRESS
```
* then run the caches, it will ask for the number of caches to run (default 5)
```
./populate_caches_public.sh
```

**Run user**
* in the instance that is planning to run multiple users:
* first change the tracker address in development.ini and tracker_address.txt using following command
```
python change_tracker_address.py SERVER_ADDRESS
```
* then run the users, it will ask for the number of users to run (default 5)
```
./populate_users.sh
```
* this script will populate multiple users that will randomly choose the existing movies in the server, after watching the previous one


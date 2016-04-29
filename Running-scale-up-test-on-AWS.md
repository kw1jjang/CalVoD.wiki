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
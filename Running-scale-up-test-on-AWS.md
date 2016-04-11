here is how you run AWS:

1) copy the attached NVirginakey.pem file into your  ~/.ssh/ (the path can be configured later)
2) if the path is different, make sure to change the path in aws_start.sh
3) run AWS with:
	./aws_start.sh c1     (for chen’s instance)
4) you are in EC2 instance, cd P2PVoD
5) git reset --hard, git pull, etc
6) make sure around line 743 of server.py (the line for AWS is uncommented, and line before it is commented)
	# Register server to tracker 
	# public_address = server_address[0] #for local 
	public_address = urllib2.urlopen('http://icanhazip.com').read().strip('\n') #for AWS

7) now you can run tracker and server locally on AWS, equivalently public for other nodes
8) the public ip address for that instance is 52.22.160.180, which can be found in aws_start.sh


to copy files from local to AWS (key pair is the NVirginakey.pem)
	
scp -i PATH_TO_KEY_PAIR PATH_TO_LOCAL_FILE ec2-user@EC2_IP_ADDRESS:DESTINATION_PATH

for example: scp -i ~/.ssh/NVirginakey.pem ~/Desktop/movie.mkv ec2-user@52.22.160.180:~/P2PVoD/movie.mkv
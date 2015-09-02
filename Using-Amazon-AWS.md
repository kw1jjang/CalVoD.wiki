**EC2 Server updates**
* System created Wed. 9/12
* System updated Fri. 9/21 ("sudo yum update")
* System updated Sun. 10/7 ("sudo yum update")

**IP Specifics**
* EC2 Server behind a firewall
* Private IP: 10.29.147.60
* Public IP: 107.21.135.254
* All ports specified as connectable

**How the FTP server library works**
* One main class, FTPHandler that has all commands.
* Stores a dictionary of commands (all four-letter commands)
* Defines a python function for each command ftp_<commandname>.
* Existing library has implementation to call commands using some string concatenation and function passing.
* DTPHandler manages the socket connection. This class should not be modified if possible.
* Main code that connects the channel and processes sending/reception of data:
[[code]]
    def handle_accepted(self, sock, addr):
        """Called when remote client initiates a connection."""
       ...
       # delegate such connection to DTP handler
        if self.cmd_channel.connected:
            handler = self.cmd_channel.dtp_handler(sock, self.cmd_channel)
            if handler.connected:
                self.cmd_channel.data_channel = handler
                self.cmd_channel._on_dtp_connection()
[[/code]]

**Allowing Users to log on:**
* pyftpdlib (http://code.google.com/p/pyftpdlib/)
* Create ftp server with private IP, port 21 (21 is FTP by convention)
* Specify passive IP to be public IP ("masquerade_address")
* All users should connect passively, because majority of users tend to be behind firewalls as well and have this public/private IP discrepancy.
* All users are anonymous to avoid logging users/pws.

[[code]]
    authorizer = ftpserver.DummyAuthorizer()
    authorizer.add_anonymous("/home/ec2-user", perm='elr')
    handler = StreamHandler
    handler.authorizer = authorizer
    handler.masquerade_address = '107.21.135.254'
    handler.passive_ports = range(60000, 65535)
    address = ("10.29.147.60", 21)
    ftpd = ftpserver.FTPServer(address, handler)
    ftpd.serve_forever()
[[/code]]

* To change the operation of pyftpdlib, try your best to inherit classes made in pyftpdlib, then change inherited functions. Change pyftpdlib as little as possible.

**Implemented "Streaming" version 10/15/12**
* While a cap on the data transmission size has been implemented, the python read() command adds a few bytes onto the end. That is, if 100 byte is specified, it may read 140 bytes, and then the client receives 124 bytes. Not sure of why this is the case.
* Original FTPHandler file is wrapped in a class called StreamFTP. This class does little more than call the modified classes; the original logic is mostly unchanged. However, this class makes it easier to debug by printing out statements at certain times.
* Connection times packets to send by using a modified Producer, FilePacketProducer, that waits before reading more from a particular file.
* The file is read once, and that file will stay open while a max number of bytes specified by FilePacketProducer.buffer_size is read at any time.
[[code]]
class FilePacketProducer(ftpserver.FileProducer):
    """Wraps around FileProducer such that reading is limited by
    packet_size.
    Before more() returns data, it waits one second, then transmits the size
    specified by its buffer, plus a little bit more.
    Default buffer_size is 65536 as specified in FileProducer.
    """
    ...
    @staticmethod
    def set_buffer_size(buffer_size):
        FilePacketProducer.buffer_size = buffer_size

    def more(self):
        time.sleep(self.wait_time)
        data = super(FilePacketProducer, self).more()
        # outputStr = "Size of packet to send: %d\n" % sys.getsizeof(data)
        # sys.stdout.write(outputStr)
        # sys.stdout.flush()
        return data
[[/code]]
* DTPHandler also has a few buffer-size properties. Since DTPHandler is the main handler that calls producers, its buffer-size needs to be reduced as well.
* A new class, DTPPacketHandler, was created to have a setter function to set the buffer size as needed.
[[code]]
class DTPPacketHandler(ftpserver.DTPHandler):
    """Wraps around DTPHandler. Enables buffer_size to be set.
    """
    ...
    @staticmethod
    def set_buffer_size(out_buffer_size):
        DTPPacketHandler.ac_out_buffer_size = out_buffer_size

[[/code]]

**Adding the movie-listing capability:**
* Edited the following commands to have "streaming" abilities:
[[code]]
    def ftp_LIST(self, path):
        """Return a list of files from the movie directory:
        A: <movie 1>
        B: <movie 2>
        """
[[/code]]

created a MovieLister class, specifically for the LIST command.  It takes the file listing and outputs it as a set of filenames, each with a number so the user can select a file to download by number.
[[code]]
class MovieLister(BufferedIteratorProducer):
    def __init__(self, iterator):
        super(MovieLister, self).__init__(iterator)

    def more(self):
        """Attempt a chunk of data from iterator by calling
        its next() method different times.  Also, number each
        file so the user can select the file by number, and
        simplify the output.
        """
        buffer = []
        i = 1
        for x in xrange(self.loops):
            try:
                next = self.iterator.next()
                next = next.split('file-')[-1]
                buffer.append(str(i) + ': ' + next)
                i += 1
            except StopIteration:
                break
        return ''.join(buffer)
[[/code]]

This also necessitated modifying the FTP_LIST method, so it pulls up the file listing from the movies directory.
[[code]]
        movies_path = '/home/ec2-user/movies'
        try:
            iterator = self.run_as_current_user(self.fs.get_list_dir, movies_path)
        except OSError, err:
            why = _strerror(err)
            self.respond('550 %s.' % why)
        else:
            producer = MovieLister(iterator)
            self.push_dtp_data(producer, isproducer=True, cmd="LIST")
[[/code]]

Also, as can be read in the MovieLister class, the filenames are found by splitting the listing lines at "file-", so the files in the /movies/ directory must be named beginning with "file-" so the MovieLister finds them.  We may want to change this later.
One problem encountered while integrating this change with server.py was that the modified sending methods meant that the server does not hang up while sending the directory listing to the client.  It also doesn't seem to timeout like the file-sending method Lisa wrote.

**
I will add some explanations here. I will describe an example and it will basically answer your questions. Please feel free to raise any question if you have.

FILE : 1hr video of 1Mbps streaming rate
           First of all, size of movie is, 1Mbps * 3600 secs = (1/8)MB/s * 3600 s = 450 MB.
SCENE : Let's assume that we define a scene as 10 secs of video. There will be 360 scenes.
              I will implement this part because you need to consider the video format and stuffs in order to cut a video into a sequence of 10 secs of short videos. Don't worry about this part. (You can just use multiple 10secs of video if you want to assume that you are given these sequences)
              Then, each scene's size will be (1/8) * 10 = 1.25MB. Note that this size slightly vary like from 1MB ~ 1.5MB
CHUNK : Here, we apply erasure codes on each scene. The example script I uploaded does this. 
                It first divides a scene into uncoded k chunks. Let's say k = 20 here.
                And then generate (n-k) more chunks which are coded chunks. Let's assume n = 40, then it will create 20 more chunks which has same size of other files.
                (ex; Before code {a_1, a_2, ..., a_20} => After code {a_1, ..., a_20, b_1, ..., b_20} where each b_i are some mixture of {a_i}s. For example, b_1 = 2*a_1 +  4*a_2 ... + 7*a_20, something like this.)
                Each chunk's size will be roughly 1.25MB/20 ~= 60KB. (assuming the scene size was 1.25MB)

OK, this is the setting. Then what does FTP server have to do? So far, all these things can be easily done.
1. Take a video => chop in to scenes (by Kangwook)
2. Take a scene => chop in to 20 chunks => code => take 20 more coded chunks => keep 40 chunks. (this is called (40,20) code) (by Kangwook)

Right? FTP server does not have to worry about all these stuffs. The only thing it has to know is 'How this file is stored'.
For example, let's say I specify a rule to store this movie as below. Imagine the following shows how actually a movie is stored in the server.

\Movies\MovieTitle\Movie1.avi : Original file
\Movies\MovieTitle\Movie1.txt : Meta file. It includes how many scenes are here, what are n and k.
\Movies\MovieTitle\Scene001_01.chunk : From 001_01.chunk to 001_40.chunk, these are chunks from scene1.
\Movies\MovieTitle\Scene001_02.chunk
...
\Movies\MovieTitle\Scene001_40.chunk
\Movies\MovieTitle\Scene002_01.chunk : From 002_01.chunk to 002_40.chunk, these are chunks from scene2.
\Movies\MovieTitle\Scene002_02.chunk
...
\Movies\MovieTitle\Scene002_40.chunk
...

\Movies\MovieTitle\Scene360_01.chunk : From 360_01.chunk to 360_40.chunk, these are chunks from scene360, the last scene.
\Movies\MovieTitle\Scene360_02.chunk
...
\Movies\MovieTitle\Scene360_40.chunk

Then, ftp server roughly has to do only these things upon a video request. (note that all the files are already given as above).
1. At t=0, read the meta file. Read how many scenes are there, what are (n,k).
2. t=0~ t=10s, try to send as many chunks out of "Sceen001_01.chunk" ~ "Sceen001_40.chunk" as possible.
 Or, if a user assigned a set of chunks, try to send as many chunks as possible out of the given set. This will happen when a user connects to multiple caches.
3. Repeat this every 10 secs.

The key thing I want to tell you is there might be nothing complicated to do with FTP server you already have implemented. You can also imagine each chunk is requested by a single ftp request and sent by the server, even though this will highest overheads. Or, you can also imagine each scene is requested every 10 secs and ftp server considers those 40 chunks.
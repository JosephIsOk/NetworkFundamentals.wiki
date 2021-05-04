NOTE: The commands in this lab primarily focus on Linux (specifically Xubuntu).

## How to login to the FTP server

* To login, open up terminal and type in the command `ftp -i (server address)`. You should be prompted with a username and password to enter. End result should look something like this:

![example1](https://user-images.githubusercontent.com/70912131/116951214-e9569b00-ac8f-11eb-87b7-f7996c2538b8.PNG)

## How to upload files to the FTP server

* To upload files to the server, after having an established connection to an FTP server, go into passive mode first by typing in `passive`. Then type in the command `put (textfile.formattype)`. I've only tried this with a text file but it should theoretically work with any sort of file (mp3, mp4, etc.).
End result should look something like this:

![example2](https://user-images.githubusercontent.com/70912131/116951443-874a6580-ac90-11eb-8e1e-07463d97d76a.PNG)

(NOTE: If you want to look what's already stored in an FTP server, type in the command `ls`).

## How to download files from an FTP server

* Before you download a file, you can set up a directory so that way the download will end up in a specific location in which you can find. To do this, type in the command `lcd (directory)`.

* Once you have a connection established to the FTP server and you know what file you want to download, type in the command `get (filename)`. This should download the file from the server.
End result should look something like this:

![deliverable3](https://user-images.githubusercontent.com/70912131/116951659-1ce5f500-ac91-11eb-9dff-cf9ccc84e711.PNG)
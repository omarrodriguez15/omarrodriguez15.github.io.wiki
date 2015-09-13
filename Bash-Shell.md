##Bash Scripts
Create a text file with some commands in it. I usually add a .sh extension but it is not necessary it can be .txt or no extension at all.
Set proper permissions

    >chmod 755 scriptName
Run the script

    >./scriptName

##Simple Bash Cmd's
$(xxx) will denote a variable where xxx is a small description of what the variable should represent  
All of these commands have optional flags that can be used to get more out of each command for more detailed information on these and all other commands on either bash shell or many other shells visit [this cool and Useful website](http://ss64.com/) 

    or man $(commandName)

Change directory

    cd $(target)

List directory

    ls 

Move file or rename file

    mv $(srcFile) $(targetFolder) 
    or
    mv $(originalFile) $(renamedFile)

Make a new directory(folder)

    mkdir $(directoryName)

###Grep
Get regular Expression, a regular expression line processor. Simply, it process a file or files using regular expressions you feed it.
The following will find every exact instance of 'test' in the test.txt file. This is a case sensitive command by default.

    grep 'test' test.txt

Here the '-i' flag turns case sensitivity off, so every instance of test is found regardless of the case of any letter.  

    grep -i 'test' test.txt

##SSH

####SSH to TAMU server
This is on a mac or bash shell, on windows a alternate option would be used like putty

    ssh -l $(username) $(servername)

####SSH more general

    ssh -i pemFileHEre.pem ubuntu@serverConnectioHEre

####This copies a file from one computer using a secure connection in this example it is even more secure default because it is being authenticated with the PEM file 

    scp -i pemFileOptional.pem fileORDirBeingSentHere ubuntu@serverNameHere:~/(destinationhere)

####SSH UBUNTU

    sudo apt-get update
    sudo apt-get install ssh
    ifconfig //look for inet address

From remote shell with ssh already installed

    ssh <username>@<server address>

I had some issues here initially with the password for the user not being accepted.

    cd ~/etc/ssh/
    vim ssh_config

Now edit the ' PasswordAuthentication yes ' to ' PasswordAuthentication no ' this is just to get ssh working. Eventually a encryption key file should be generated.

###On Mac  
This will start a simple webserver from any directory specify the port and your up and running. The command is case sensitive!

    python -m SimpleHTTPServer 8000
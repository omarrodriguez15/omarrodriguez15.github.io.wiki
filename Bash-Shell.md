## Bash Scripts
Create a text file with some commands in it. I usually add a .sh extension but it is not 
necessary it can be .txt or no extension at all.  
Set proper permissions so you can execute the command
```
chmod 755 scriptName
```
Run the script
```
./scriptName
```
## Simple Bash Cmd's
All of these commands have optional flags that can be used to get more out of each command 
for more detailed information on these and all other commands on either bash shell or 
many other shells visit [this cool and Useful website](http://ss64.com/)  

Or run the following
```
man commandName
```
Change directory
```
cd /path/destination/
```
List directory
```
ls 
```
Move file or rename file
```
mv /path/to/src/srcFile /path/to/target/ 
or
mv orginaleFile.txt newFile.txt
```
Make a new directory(folder)
```
mkdir newFolderName
```
## Grep
Get regular Expression, a regular expression line processor. Simply, it process a file or files using regular expressions you feed it.
The following will find every exact instance of 'test' in the test.txt file. This is a case sensitive command by default.
```
grep 'test' test.txt
```
Here the '-i' flag turns case sensitivity off, so every instance of test is found regardless of the case of any letter.  
```
grep -i 'test' test.txt
```
## SSH

This is on a mac or bash shell, on windows a alternative option would be used like putty
```
ssh -l userName serverName
Or
ssh userName@serverName
```
Say you don't have explicit credentials but you have a .pem file
```
ssh -i pemFileHEre.pem ubuntu@serverConnectioHEre
```
## SCP  
#### This copies a file from one computer using a secure connection in this example it is even more secure default because it is being authenticated with the PEM file 
```
scp -i pemFileOptional.pem fileORDirBeingSentHere ubuntu@serverNameHere:~/destination/folder/Here/
```
#### Ssh setup Ubuntu
```
//Updates apt-get list thing
sudo apt-get update

//installs ssh 
sudo apt-get install ssh

//Kinda like ipconfig for windows
ifconfig //look for inet address
```
From remote shell with ssh already installed
```
ssh userName@server address
```
I had some issues here initially with the password for the user not being accepted.
```
cd ~/etc/ssh/
vim ssh_config
```
Now edit the ' PasswordAuthentication yes ' to ' PasswordAuthentication no ' this is just to get ssh working. Eventually a encryption key file should be generated.


#### Useful utility while ssh into a server 
The screen utility. It creates a virtual shell where you can run processes that will not be sent terminating signals (signalhup) when ssh connection is terminated. Use ctrl+a,c to create a new screen and ctrl+a,n to switch to next screen.
```
//Creates a virtual screen 
screen

//List the virtual screens you have open
screen -list

//switches to the specified screen given from -list flag
screen -r <Name of screen>
```

## Command Explanations
The following is a command that is used to find if the mongo daemon is running. 
The mongo daemon is a background process therefore you cannot see it by simply running 
'ps'. So we use aux after ps which 'a' says to show processes for all users, 
'u' tells it to show the user/owner, and most importantly 'x' tells it to show all process 
not attached to the terminal. 

The pipe directly after the 'ps aux' command basically tells the shell to send the result 
of 'ps aux' to the next command. Or simply put 'A | B' pipe result of A to B.

The '-i' flag used in the grep command is unnecessary but I include it out of habit and 
just incase. This command can be useful to find any command running on a computer 
through the terminal by replacing the word in the single quotes. This is very helpful 
because there are normally lots of process running at once on most computers and it can be 
difficult to find a specific process.
```
ps aux | grep -i 'mongod'
```
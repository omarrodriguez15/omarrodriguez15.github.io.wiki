## Local server
This will start a simple webserver from any directory specify the port and your up and running. The command is case sensitive!
```
python -m SimpleHTTPServer 8000
```

## Giving an ip a nickname locally
```
sudo vim /etc/hosts
```
add an Ip address followed by the nickname you want for it then save.

## Using USB drive through Terminal
This should list the drives you have connected. Then change directory to the desired drive.
```
ls /Volumes/
cd /Volumes/DRIVENAME
```

## Library directory  
Each user has it’s own Library folder “/Users/shortname/Library” where application data and settings are stored, e.g. from Mail, iCal, Address book, Safari, all your preferences, …

“/Library” is the global Library folder where applications store stuff that is common to all users of the Mac e.g. dependencies, scripts,

“/System/Library” is pretty much the core of Mac OS X and should not be touched by the user. In there you find pretty much everything that makes Mac OS X tik like the “Finder.app” and whatnot.

## The dock in OSX
The following changes a property value that is used to determine how fast to display the dock
0 will make it display super fast!
```
defaults write com.apple.dock autohide-time-modifier -int 0
//refresh the dock
killall dock
```

## The /.ssh/ directory
use to store .pem files and ssh config files

## Ssh Config file
```
Host profileName
  HostName hostName
  User userName
  IdentityFile ~/path/filName.pem
Host profileName2
  HostName hostName2
  User userName2
  IdentityFile ~/path/filName2.pem
```

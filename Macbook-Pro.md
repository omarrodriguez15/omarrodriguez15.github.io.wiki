###The dock in OSX
The following changes a property value that is used to determine how fast to display the dock
0 will make it display super fast!

    defaults write com.apple.dock autohide-time-modifier -int 0
    //refresh the dock
    killall dock

###Giving an ip a nickname locally

    sudo vim /etc/hosts

add an Ip address followed by the nickname you want for it then save.

###/.ssh/ directory
use to store .pem files and ssh config files

###ssh Config file

    Host profileName
      HostName hostName
      User userName
      IdentityFile ~/path/filName.pem
    Host profileName2
      HostName hostName2
      User userName2
      IdentityFile ~/path/filName2.pem


###Using USB drive through Terminal
This should list the drives you have connected. Then change directory to the desired drive.

    ls /Volumes/
    cd /Volumes/DRIVENAME

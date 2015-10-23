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
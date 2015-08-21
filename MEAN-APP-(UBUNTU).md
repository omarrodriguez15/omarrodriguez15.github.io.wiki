#Introduction 
Ubuntu is a Debian-based Linux OS, it is based on free software and named after the Southern African philosophy of ubuntu (meaning "human-ness" or "humanity towards other"). Many people either dual boot their machines with Ubuntu or use a Virtual machine. I choose to use a virtual machine so that I can still use windows without having to restart the computer. Also taking snapshots of different states of the ubuntu image is very useful. Ubuntu is opensource and free to download and install.

There are many options for virtual machines such as VmWare Virtual box etc. I choose to use virtual box because the free version has more features that are useful than the free version of VmWare.

##MEAN Ubuntu Set-up  

####Install Node.js  

    sudo apt-get install nodejs  
####Package manager for node.js  

    sudo apt-get install npm

#######NPM was having difficulty accessing npm regisrty with the following error
```html
    npm http GET https://registry.npmjs.org/npm
    
    npm ERR! Error: failed to fetch from registry: npm
```
run the following cmd

    npm config set strict-ssl false
    

####Install Grunt  

    sudo npm install -g grunt-cli
  
Grunt is a automation tool it runs mundane task.

####Install bower  

    sudo npm install -g bower
Bower is a package manager, it facilitates the use of packages in your tools and workflow...  
  
####Install Sequalize  

    $ npm install --save sequelize

    # And one of the following:
    $ npm install --save pg pg-hstore
    $ npm install --save mysql // For both mysql and mariadb dialects
    $ npm install --save sqlite3
    $ npm install --save tedious // MSSQL


####Other  
In project directory  
    
    npm init
    
  
  
####Ignore This bottom part for now
Install MongoDB  
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10  
  
    echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list  
  
    sudo apt-get update
  
    sudo apt-get install -y mongodb-org

  
####Instal MySql  

    sudo npm install -g node-mysql




##Intro
[Yeoman](http://yeoman.io/) is a scaffolding tool for web applications. Essentially what yeoman does is gives you a huge store of 'generators' either made by yeoman or user created. These generators generate skeletons or boilerplate code need to get started with a certain framework new component or whatever you want. [Check out Yeoman Generators!](http://yeoman.io/generators/)

##Getting started
#####Installing yeoman

    npm install -g yo  

#####Installing a generator
Optionally use the '-g' flag to install the generator globally if you will use the generator in multiple places.

    npm install generator-angular

####Use a generator
Run the following command in a directory where you want your application to live. This particular generator for angular will build the client side project using angular and bootstrap, you can optionally choose to include or exclude angular packages.(I normally only check ng-route)

    yo angular

Follow on screen dialog to configure the generator to meet your project specifications. Generating everything might take a few minutes so take a sip of coffee and be patient!

Now to test that everything generated correctly lets test it. First make sure the mongo daemon is running in the background.If it isn't view [starting mongo daemon](https://github.com/omarrodriguez15/omarrodriguez15.github.io/wiki/MongoDB#mognod)

    ps aux | grep -i 'mongod'

[(Command Explanation)](https://github.com/omarrodriguez15/omarrodriguez15.github.io/wiki/Bash-Shell#command-explanations)

Now run use grunt to run a local server. The following command will startup a local server run unit test and then when everything is done it will open up a browser window with your project. Also as you make changes to the code the grunt service will automatically detect the change and refresh the browser window.

    grunt serve

TODO:Make clearer???
The previous command will send all the files for the web app which is done for debugging reasons. To see what an end user will eventually see once you are ready to deploy run the following command.

    grunt
    grunt serve:dist

This will create a smaller more lightweight project that is minified and ready to be shipped and then ran locally using grunt again. Note if you check your browser debugger you will see the script, html, and sass files are ugly and for the most part unreadable.

Later in your app building process once you are ready to migrate to a production environment run the following command which will uglify and minify your project into a significantly smaller package.

    grunt

This will create a 'dist' directory this directory is ready to be put on your production ready server.



######Angular Fullstack
Angular fullstack is a current favorite it sets up a fullstack MEAN(MongoDB Express Angular Node) application. Along with the common MEAN stack it also include options for including Websockets and authentication of users. The authentication uses either user generated login or social media verification, Which is very cool! Also if Websockets is checked you get a simple demo on the home page that uses Websockets to synchronize across multiple client instances, also very cool! The authentication uses [JWT](http://jwt.io/) to securely send cookie or user info to the server. Also all .gitignore files are set up to prevent source control from checking in config files and other directories and files that shouldn't be checked in.



###Adding packages for postgres

install pg and pg-hstore

    npm install -save pg
    npm install -save pg-hstore
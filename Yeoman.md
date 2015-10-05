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

Now to test that everything generated correctly lets test it. First make sure the mongo daemon is running in the background.

    ps aux | grep -i 'mongod'

[(Command Explanation)](https://github.com/omarrodriguez15/omarrodriguez15.github.io/wiki/Bash-Shell#command-explanations)

######Angular Fullstack
Angular fullstack is a current favorite it sets up a fullstack MEAN(MongoDB Express Angular Node) application. Along with the common MEAN stack it also include options for including Websockets and authentication of users. The authentication uses either user generated login or social media verification, Which is very cool! Also if Websockets is checked you get a simple demo on the home page that uses Websockets to synchronize across multiple client instances, also very cool! The authentication uses [JWT](http://jwt.io/) to securely send cookie or user info to the server. Also all .gitignore files are set up to prevent source control from checking in config files and other directories and files that shouldn't be checked in.


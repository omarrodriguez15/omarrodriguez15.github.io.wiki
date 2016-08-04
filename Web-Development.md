
''<script>alert("I am an alert box!");</script>''


#Intro  
I will try to document learning Web development on this page and will eventually break up into smaller modules if/when this page becomes too large.
#Node.js  
###Overview  
My understanding of node.js so far in a nutshell is javascript that can run server side. It is a platform not a framework, it has access to files, sockets, databases etc. This platform is used if you want to use javascript for your full stack in web development.  

Node has many 'modules' you can download and use with the command $> npm install  [module name]  
#Pusher
pusher is a library to present real time data with angular.  
  
##Helpful Utility
With web development you likely be installing or downloading lots of dependencies using npm or bower. Some of these dependencies have there own dependencies and those dependencies depend on other dependencies etc. So if and when you try to delete the folder that contains these dependencies like node_modules or bower_components you sometimes get errors that the folder can't be deleted because the path is too long. There is a node module that can help avoid this error.

It's called [rimraf](https://github.com/isaacs/rimraf) install globally using the following command.

    npm install -g rimraf

And use in the following way

    //rimraf <PATH>
    rimraf node_modules
   

#MEAN Stack
###(MongoDB or MySql, Express.js, Angular.js, Node.js)  
MEAN is a full stack that uses MogoDB or MySql as a database and I believe ORM(object relational mapping). Express.js is used as the javascript framework. Angular.js is used for the client side or frontend along with someother framework or tools such as bootstrap or Yoeman.

##Creating Rest API  
####Create the Model  
basically define a schema for an object  
####Create the Controller  
####Create the Routes  


#Ruby on Rails  
####TODO add more info
A great ruby web development framework very popular. For my current project not going to research this too much because it might be a little too slow for what I am trying to do. I have found that for real time applications ruby on rails would work but isn't a top choice.

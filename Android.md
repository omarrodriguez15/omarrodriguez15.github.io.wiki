# Overview
[Android](https://en.wikipedia.org/wiki/Android_(operating_system)), an OS based on the 
Linux kernal, started as an open source OS for 
mobile/embeded devices. Sometimes called AOSP referring to the open source project. 
Google in 2012 started decoupling there Google Play Services from the open source project.
The Android that most people are familiar with and use everyday is heavily rely on Google Play
Services which are not Open Source. 

Most "native" developement for android is done using Java. The IDE of choice for Java developement
is either NetBeans or Eclipse. These two IDE's were what most developers used up until recently
when Google introduced there own IDE called Android Studio. 
[Android Studio](https://developer.android.com/studio/), built on top of 
Net beans (I believe), is now the go to IDE for Java Android Developers.

Recently [Xamarin](https://developer.xamarin.com/guides/android/) has been creating a lot of comotion in the Mobile development sphere. To learn
more about that check my Xamarin post(Eventually). Whats important here is it is a nice alternative
to writing "native" android applications in C#. 


# C#

More To come...

# Java

#### Important notes
When following android tutorials on the developer website make sure to keep in mind their 
code is not easily copied and pasted into your editor and expected to run bug free. 
Many of the code snippets are missing try catch blocks, import statements, and other minor 
details that they cut out to make the code more readable. A perfect example is making network 
calls in their documentation the code does not show or inform the reader that network 
calls must be done in a separate thread. In order to make network calls you have to create 
a class that extends the async task class and make the request in a separate thread from 
the main UI thread. 



## Setup 
#### [Make sure SDK is installed](https://youtu.be/OjKwzTy3pRA) 

#### [Install Android Studio IDE](https://youtu.be/OtJyRojW8t4)  

## Emulator Problems

After Install make sure enviornment variable for Emulator is set  
```
Variable -> ANDROID_AVD_HOME  
Value -> C:\Users\<username>\\.android\avd  
```

If getting error about intel HAX not installed or not configured properly, use sdk manager 
to download it. Now go to your SDK directory 
(C:\users\username\AppData\Local\Android\sdk, generally). In this directory Go to 
extras > intel > Hardware_Accelerated_Execution_Manager and run the file named 
"intelhaxm-android.exe". Restart Android Studio.

## Importing other peoples projects
In Android Studio close any projects that may be open. Click the import project option. 
If any dialog's come up you should be safe to leave the default option and click next. 
After a varying time period you may see some errors appear at the bottom of your screen. 
The most common errors I have seen are that a certain api version is not installed. 
Usually you can just click on the link in the error message and it will open up SDK Manger 
where you can view available api versions and the ones you have installed. Make sure to 
check and apply the appropriate api version. Now you should be able to build the project 
and run it in an emulator.

## Gradle
Gradle is a build system. It takes care of dependencies for a given project and runs 
scripts to make sure you can build and deploy your project.

## Resources
* [Android Developer Blog](http://android-developers.blogspot.com/)
* [Wifi P2P](https://developer.android.com/guide/topics/connectivity/wifip2p.html)  
* Service Discovery  
  * JmDNS [example project](https://github.com/alwx/android-jmdns) for andriod.  
  * Androids native way to use [Service Discovery](http://developer.android.com/training/connect-devices-wirelessly/nsd.html)

##Overview

###Http Request with Volley  
First you need to add the Volley library to your project. Easiest way to do this is by adding the following line to your gradle build.gradle script in the dependencies section add:

    compile 'com.android.volley:volley:1.0.0'



###Important notes
When following android tutorials on the developer website make sure to keep in mind there code is not easily copied and pasted into your editor and expected to run bug free. Many of the code snippets are missing try catch blocks, import statements, and other minor details that they cut out to make the code more readable. A perfect example is making network calls in their documentation the code does not show or inform the reader that network calls must be done in a separate thread. In order to make network calls you have to create a class that extends the async task class and make the request in a separate thread from the main UI thread. 

##Importing other peoples projects
In Android Studio close any projects that may be open. Click the import project option. If any dialog's come up you should be safe to leave the default option and click next. After a varying time period you may see some errors appear at the bottom of your screen. The most common errors I have seen are that a certain api version is not installed. Usually you can just click on the link in the error message and it will open up a dialog where you can view available api versions and the ones you have installed. Make sure to check and apply the appropriate api version. Now you should be able to build the project and run it in an emulator.

###Gradle
Gradle is a build system. It takes care of dependencies for a given project and runs scripts to make sure you can build and deploy your project.

##Setup 
####Make sure SDK is installed  
https://youtu.be/OjKwzTy3pRA

####Install Android Studio IDE  
https://youtu.be/OtJyRojW8t4  

##Emulator Problems

After Install make sure enviornment variable for Emulator is set  
-User variables for <username>  
Variable -> ANDROID_AVD_HOME  
Value -> C:\Users\<username>\\.android\avd  

If getting error about intel HAX not installed or not configured properly, use sdk manager to download it. Now go to your SDK directory (C:\users\username\AppData\Local\Android\sdk, generally). In this directory Go to extras > intel > Hardware_Accelerated_Execution_Manager and run the file named "intelhaxm-android.exe".  

Restart Android Studio.


#Service Discovery  
JmDNS [example project](https://github.com/alwx/android-jmdns) for andriod.  
Androids native way to use [Service Discovery](http://developer.android.com/training/connect-devices-wirelessly/nsd.html)

##Resources
[Android Developer Blog](http://android-developers.blogspot.com/)


#[Wifi P2P](https://developer.android.com/guide/topics/connectivity/wifip2p.html)  
(This section is in progress)
Connect directly to other android devices running android 4.0 and higher using WiFi(no internet needed)  

First thing to do is create a [Broadcast Receiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html) class that inherits from Broadcast Receiver. This receiver will allow us to react to intents that we are interested in.  

Make sure to add all the required permissions to the manifest and tell android the minimum sdk allowed is 14. In the main activity we want to create an intent filter with all the actions we want android to send to our broadcast receiver. In the activity we want to register the intent filter along with our listener(Custom Broadcast receiver) OnResume() and we want to remember to unregister it OnPause().  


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
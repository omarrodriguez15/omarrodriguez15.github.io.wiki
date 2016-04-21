##PowerShell Introduction  
[Resource web page](http://ss64.com/)

###Commandlets
Generating File Check Sum 

    Get-FileHash filename.txt -Algorithm SHA256


###Create a profile Example
Store in a powershell script and place the script wherever your shell normally starts then
just execute the script on startup.

    $vagrantPath = "C:\HashiCorp\Vagrant\bin"

    if (!($env:Path).Contains($vagrantPath))
    {
        echo "enviornment path does not contain vagrant"
        $env:Path += ";"+$vagrantPath+";"
    }

    $pd = (Get-Host).PrivateData
    $pd.ErrorBackgroundColor = "red"
    $pd.ErrorForegroundColor = "white"
    $pd.WarningBackgroundColor = "yellow"
    $pd.WarningForegroundColor = "black"


### List of Powershell windows enviornment variables

    Get-ChildItem -Path Env:* | Sort-Object Name
    Name (Key)           Value 
    --------                  --------------------------------------- 
    ALLUSERSPROFILE C:\ProgramData 
    APPDATA C:\Users\Guy\AppData\Roaming 
    CommonProgramFiles C:\Program Files\Common Files 
    COMPUTERNAME WIN7 
    ComSpec C:\Windows\system32\cmd.exe 
    FP_NO_HOST_CHECK NO 
    HOMEDRIVE C: 
    HOMEPATH \Users\Guy 
    LOCALAPPDATA C:\Users\Guy\AppData\Local 
    LOGONSERVER \\WIN7 
    NUMBER_OF_PROCESSORS 4 
    OS Windows_NT 
    Path C:\Program Files\Common Files\  more...
    PATHEXT .COM;.EXE;.BAT;.CMD;.VBS;.VBE;.JS; more ... 
    PROCESSOR_ARCHITECTURE AMD64 
    PROCESSOR_IDENTIFIER Intel64 Family 6 Model 37 Stepping 5 
    PROCESSOR_LEVEL 6 
    ProgramData C:\ProgramData 
    PSModulePath C:\Users\Documents\WindowsPowerShell\Modules; more...
    PUBLIC C:\Users\Public 
    SESSIONNAME Console 
    SystemDrive C: 
    SystemRoot C:\Windows 
    TEMP C:\Users\Guy\AppData\Local\Temp 
    TMP C:\Users\Guy\AppData\Local\Temp 
    USERDOMAIN Win7 
    USERNAME Guy 
    USERPROFILE C:\Users\Guy 
    windir C:\Windows
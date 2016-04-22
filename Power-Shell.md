##PowerShell Introduction  
[Resource web page](http://ss64.com/)

###Usage Examples
**Search for string**  
This is a piping example. The 'ls' list the contents of the folder then the '|' pipes the output of ls to the 'sls' command which is an alias for Select-String. The string after the command is what the command trys to match in the folders/files/contents in the files.

    ls | sls "thisName"

**ADSI accelerator**  
[ADSI (Active Directory Service Interface) is a method for interacting with both Active Directory and local computer users and groups.](http://www.tomsitpro.com/articles/powershell-active-directory,2-786.html)
You create \[ADSI\] objects to work with active directory or other directory services, such as LDAP(Lightweight Directory Access Protocol)

Simple [Example](http://www.hurryupandwait.io/blog/in-search-of-a-light-weight-windows-vagrant-box) of Changing the username and password for Administrator account and setting the password to never expire.

    $admin=[adsi]"WinNT://./Administrator,user"
    $admin.psbase.rename("vagrant")
    $admin.SetPassword("vagrant")
    $admin.UserFlags.value = $admin.UserFlags.value -bor 0x10000
    $admin.CommitChanges()

**Generating File Check Sum**

    Get-FileHash filename.txt -Algorithm SHA256

**List of Powershell windows enviornment variables**

    Get-ChildItem -Path Env:* | Sort-Object Name

**Writing to console**  

    Write-Host "Hello World!"

**Pause in a script**  

    $x = $host.UI.RawUI.ReadKey("NoEcho,IncludeKeyDown")
    or  
    Wait-For-Keypress "Hey press a key"

**Reboot and Resume**  
If you ever need to reboot in the middle of a script and resume from where you left all check out [this tutorial.](http://www.codeproject.com/Articles/223002/Reboot-and-Resume-PowerShell-Script)

###Tips
**Create a profile**  
This is useful if you are always changing directory to somwhere else other than the original powershell working directory. Store in a powershell script and place the script wherever your shell normally starts (usually in the %windir%\system32\) then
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

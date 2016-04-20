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
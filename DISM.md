## DISM(Deployment image management solution)  
Command line tool used to service system images. It services .wim, .vhd or .vhdx images.

Can be used to service offline images or online images(the current os your on).
Used a lot to enable features and roles on windows. Can be found in %SystemRoot%\system32\.  
  
**List Available Features**   
`dism /online /get-features`  
  
**Install Telnet client via elevated command prompt using DISM.**  

    dism /online /Enable-Feature /FeatureName:TelnetClient
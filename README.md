# GPVPN
Custom installer using the lastest version.   
   
Windows Installer (PowerShell - Run as Administrator):   
$ProgressPreference = 'SilentlyContinue'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; iex ((New-Object System.Net.WebClient).DownloadString('https://github.com/wjadams17/GPVPN/releases/latest/download/Install-GlobalProtect.ps1'))   

Windows Installer (Command Prompt - Run as Administrator):   
Powershell Set-ExecutionPolicy -Scope Process Bypass $ProgressPreference = 'SilentlyContinue'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; iex ((New-Object System.Net.WebClient).DownloadString('https://github.com/wjadams17/GPVPN/releases/latest/download/Install-GlobalProtect.ps1'))

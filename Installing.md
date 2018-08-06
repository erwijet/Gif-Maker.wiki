**NOTE!!! This project is dependent on the _Microsoft .NET Framework v4.5.2_**

This will be installed automatically with Gif Maker if the ClickOnce installer is used. Furthermore, the ClickOnce installer will auto-check for updates from the [Github Repo](http://github.com/erwijet/Gif-Maker).

***

### Install by hand

1. Download the ClickOnce package .zip file. This can be found on the [Gif Maker Page](http://erwijet.github.io/Gif-Maker) or can be downloaded [here](https://github.com/erwijet/Gif-Maker/releases/download/v1.0.0/ClickOnce.Installer.zip).

2. Extract the contents of the .zip file.

3. Navigate inside the extracted ClickOnce.Installer folder.

4. Verify that _setup.exe_ and _Gif Maker.application_ are the **only** files inside.

5. Inside the extracted ClickOnce.Installer folder, run _setup.exe_.

### (Windows 10) Install through Powershell


```powershell
# Set path
PS> $path = Get-Location

# Update SSL
PS> [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

# Download installer
PS> Invoke-WebRequest -Uri https://github.com/erwijet/Gif-Maker/releases/download/v1.0.0/ClickOnce.Installer.zip -Outfile 'install.zip'

PS> Expand-Archive -LiteralPath $path/install.zip -DestinationPath ClickOnce
PS> cd ClickOnce/ClickOnce.installer
PS> start setup.exe
```

The following script can be downloaded [here](https://github.com/erwijet/Gif-Maker/releases/download/v1.0.0/GifMaker_Powershell_Installer.ps1).
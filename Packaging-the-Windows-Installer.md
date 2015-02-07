To make installation of the Henry CLI easy on our users, we provide a Windows Installer (.msi). To package the installer, we used the [WiX Toolset](http://wixtoolset.org/).


### WiX Source File
WiX uses a specific format of XML to write it's configuration (.wxs) files. This file determines which files are included in the installer and the installation path. It also allows you to append to the user's environment variables. At this time, we only package one installer and the source file for it is located at /Code/Platform/Installer/WindowsMSI/Henry_Installer.wxs.

If the need arises to include more files with the installation, add addition tags within the `<Component>` tag using the following format:
```
<File Id='[UniqueID here]' Name='[name of file]' DiskId='1' Source = '[name of file]' />
```

### Packaging Instructions
Once you have WiX installed and have written the .wxs file, use the following commands to package your files into an MSI.
```
<wix path>\candle.exe Henry_Installer.wxs
<wix path>\light.exe Henry_Installer.wixobj
```
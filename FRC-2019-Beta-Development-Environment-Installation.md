These are the steps to follow to install the FRC 2019 Beta development environment.
These instructions are based on the documentation at http://wpilib.screenstepslive.com/s/currentCS/m/79833.

Components:
* [OpenJDK 11](#openjdk-11)
* [Visual Studio Code](#vs-code)
* [Git for Windows](#git-for-windows)
* [TortoiseGit](#tortoisegit)
* FRC Software - use last year's software for now?
* Vendor Libraries (CTRE, Mindsensors) - use last year's software for now?

***
# OpenJDK 11
Java Development Kit

**## THESE STEPS HAVE NOT BEEN TESTED ##**

Download page: https://jdk.java.net/11/  
Download link: https://download.java.net/java/ga/jdk11/openjdk-11_windows-x64_bin.zip  

Installation instructions from [StackOverflow](https://stackoverflow.com/questions/52511778/how-to-install-openjdk-11-on-windows#52531093):

1. Extract the zip file into a folder, e.g. C:\Program Files\Java\ and it will create a jdk-11 folder (where the bin folder is a direct sub-folder). You may need Administrator privileges to extract the zip file to this location.

1. Set a PATH:

   Select Control Panel and then System.  
   Click Advanced and then Environment Variables.  
   Add the location of the bin folder of the JDK installation to the PATH variable in System Variables.  
   The following is a typical value for the PATH variable: C:\WINDOWS\system32;C:\WINDOWS;"C:\Program Files\Java\jdk-11\bin"

1. Set JAVA_HOME:

   Under System Variables, click New.  
   Enter the variable name as JAVA_HOME.  
   Enter the variable value as the installation path of the JDK (without the bin sub-folder).  
   Click OK.  
   Click Apply Changes.  

1. Configure the JDK in your IDE (e.g. IntelliJ or Eclipse).  
   **## NEEDS SPECIFIC INSTRUCTIONS ##**  
   You are set.

To see if it worked, open up the Command Prompt and type java -version and see if it prints your newly installed JDK.

If you want to uninstall - just undo the above steps.

***
# VS Code
Visual Studio Code - Integrated Development Environment (IDE)

FRC instructions: http://wpilib.screenstepslive.com/s/currentCS/m/79833/l/932382-installing-vs-code  
Download page: https://code.visualstudio.com/download  

1. Download and install VS Code.  
   _Note: VS Code version 1.25 or later is required to work properly with the WPILib plugin._

2. Install some useful plugins

   The extensions to install are:

   * For C++ coding - VS Code C++ extension
   * For Java coding - VS Code Java extension pack
   * For all teams - WPILib vsix file containing the extension  
   _Note: The WPILib extension will currently issue spurious warnings if only 1 of the two languages is installed.
   If you would like to avoid this, install both regardless of coding language._

   Language extensions are installed via the VS Code extensions library.
   
   WPILib VS Code extension:  
   Download page: https://github.com/wpilibsuite/vscode-wpilib/releases  
   Download a **VSIX** file, for example: [vscode-wpilib-2019.0.0-alpha-4.vsix](https://github.com/wpilibsuite/vscode-wpilib/releases/download/v2019.0.0-alpha-4/vscode-wpilib-2019.0.0-alpha-4.vsix)
   (Your mileage may vary.)  

   To install the WPILib extension:
   * Click on the ... button above the extensions search bar
   * Select "Install from VSIX..."
   * Select the vsix file that was downloaded in the previous step and click "Install" to install the extension.
     After the installation finishes, click "Reload Now" to restart VS Code.

***
# Git for Windows
git client for windows

**## Add instructions ##**

***
# TortoiseGit
GUI-based git interface with a Windows-like look and feel

**## Add instructions ##**

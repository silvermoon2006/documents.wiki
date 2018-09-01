## How to install multiple version of java in mac os and set the path variable.

## Step 1: First check if java is already installed in your system , if so which version it is. 

*  **cd /Library/Java/JavaVirtualMachines/** -This is the java installation directory.  

*  **ls** -This command will show you all the installed versions of java in your system.  

*  **java -version** - This command will show you which version is default and currently active in your system.
    If there is no java is installed in your system it will show you a message "No Java runtime present,
    requesting install" and it will also open a popup.  

    [[https://github.com/silvermoon2006/images/blob/master/mac/java-installation-popup.png]]


## Step 2: Go to java SDK download page of oracle site.

 Clik [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) to install java sdk 1.8  
*  Accept the terms and condition.  
*  Select the dmg file of the version you want to install and download it.


## Step 3: Install the SDK

Install the downloaded sdk , and check by the following command again to verify your installation.  
**cd /Library/Java/JavaVirtualMachines/**

## Step 4: Set the JAVA_HOME path variable.  
  Use the below commands to set up the path variable, generally the path variable in mac is setup in .bash_profile file in root directory.  

*  **vi .bash_profile** -To open the .bash_profile file in vi editor.  

*  **i** - To edit the file (from command mode to insert mode)  

*  add the following entries, and comments those versions which you don't want to make as default java version 
   for JAVA_HOME 
```bash 
export JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home"  
#export JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk1.8.0_181.jdk/Contents/Home"  
```
*  **Esc** - To escape from insert mode to command mode again.  

*  **ZZ** - To save your changes and exit from the .bash_profile file.  

## Step 5: Finally Restart your system and check your current active java version and JAVA_HOME value
```bash
    java -version
    $JAVA_HOME
    $JAVA_HOME/bin/java -version  
```

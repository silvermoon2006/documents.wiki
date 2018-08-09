Environment Setup

## Step 1 : Install JDK
  1. [Install from here](https://www.oracle.com/technetwork/java/javase/downloads/index.html)
  2. Execute the installer and follow all the direction of installation by accepting all defaults options.
  3. After the installation complete , open a command prompt and type "java -version"
  4. You should be able to see the java version you have installed as "java version 'your java version'"

## Step 2: Adding java to the class path
  While you are checking the version in command prompt and if you get a message like below:
  "Java is not recognized as an internal or external command, operable program or batch file". 
  Then in that case you have to set the JAVA_HOME path variable correctly.
   
  To fix the java path issue:
  1. Go to your installed jdk bin folder and copy the path. It should be something like this:
     ```C:\Program Files\Java\jdk1.7.0_80\bin```
  2. Open up a Windows Explorer window, click on Computer in the side panel


## Replace Java Security Files
  1. In your Java installed location navigate to \jre\lib\security
  2. Replace the US Policy and local policy JAR files



  

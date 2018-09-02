Steps to create an angular-ionic app for android and ios (for develop ios app must need a mac system to test the app).

## STEP : Angular ionic setup and development

1) Step 1:
First install the node js to your system  

2) Step 2:
Install ionic and cordova globally to run and develop the app and use the below command to install the ionic and cordova  
"npm install ionic cordova -g"  
NB: The reason of installing the ionic and cordova globally so that you can access from any where in your computer for the development.   

3) Step 3:   
Install ionic and cordova globally to run and develop the app and use the below command to install the ionic and cordova  
"ionic start <MyAppName> --type=ionic-angular"  
It will ask you option to select which type of app you nat to develop (simple blank page/ navigation option etc), you can chose any one which you wnat to develop and go ahead.  
At the end of the installation it may ask you to register in ionic site, you may avoid this.  
 
4) Step 4:  
After creating the app, now you go inside the app folder and the below command from the terminal.  
ionic serve . It will start your app and you can view the app from local host  
http://localhost:8100/  

5) Step 5:
Some important commands:  
"ionic start <MyAppName> blank --type=ionic-angular"   :This will create a blank template, else if you give tab it will create tab template.  
tabs (ionic start PROJECT_NAME tabs --type=ionic-angular ) to start with a basic tabs navigation (you'll learn more about tabs in the next lectures!)  
sidemenu (ionic start PROJECT_NAME sidemenu --type=ionic-angular ) to start with a basic sidemenu navigation (you'll learn more about sidemenus in this course section!)  
tutorial (ionic start PROJECT_NAME tutorial --type=ionic-angular ) to start with the official Ionic 2 tutorial setup  

To create a new page use the below command:  
"ionic generate page <PageName>"  


## STEP : Install Android Studio and do the setup of environment variable.  

Follow the steps mentioned in the below url to setup Andriod studio for ionic angular   
https://cordova.apache.org/docs/en/latest/guide/platforms/android/  
1) Install JDK version 17 and above  
2) Install Android studio  
3) After installation do environment setup  
   setup JAVA_HOME=C:\Program Files\Java\jdk1.7.0_51  
   After installation android stdio, setup the android environment variables.  
   ANDROID_HOME=C:\Program Files\Android\Android Studio  
4) Open Android Studio ->Configure (At the bottom of the window)-> Select "SDK Manager"  
   
   In SDK Platform Tab:  
   Then install the altest andriod version which only support by cordova,   
   you can get the details about the version which is support by cordova in the above link.  
   Example : Android 7.0 (Nougat) and its version is 24 also support by cordova mentioned in the chart of the above url.  
   
   In SDK Tools Tab:  
   Make sure the following tools are installed.  
   i) Android Platform SDK for your targeted version of Android  
   ii) Android SDK build-tools version 19.1.0 or higher  
   iii) Android Support Repository (found under "Extras")  
   
 3) Now run the following two commands from eclipse or Visul studio code:  
   a) "ionic cordova platform add android"   
   b) "ionic cordova build android --device"  

 4) Now open the android project in Visual studio by selecting the "Open an existing Android Studio Project"  
    and the select the android folder which you can find inside the platform folder of your project.  
	It will open the open the android version of your project and build.  

 5) Now in Android Studio select Tools->Android->AVD Manager  
    Select the device which you wnat to use to test your app.  
	If you do not have any device already selected, then please "create a virtual device" to select a device to test.  
    Example : Nexus 5  

 6) Now in Android Studio select Tools->Android->AVD Manager-> Select the Device ->Click on Edit Icon at right->
    It will open window-> Click on "show advance setting" -> For Boot Option select Cold Boot.  

 7) In Android Studio got File->Setting->Select Offline Work ( It will speed up your android studio)  
 
 8) Now to run the app in emulator :
    After selecting app "android" from the drop down then click on the big green arow button, it will open a window to select the emulator.  
	And the select the emulator in which you want to run your app.  


## STEP : Make your app ready for publishing to google app store

1) "ionic cordova platform add android" 
2) "ionic cordova build android --device" : To build the app in your device connected by USB  
3) "ionic cordova run android --device" : To run the app in your device connected by USB  
4) update icon.png and splash.png under resource folder of your project  
   icon.png file size should be 1024 width X 1024 height: This will be your application icon  
   splash.png file size should be 2208 width by 2208height: This will be the bacground which will display at the time lodaing the app behing the busy icon   
5) after updating use "ionic cordova resources" command to generate the icons for all devices in android and ios folder.  
6) "ionic cordova run android --device": to run the app in connected device.    
7) update the following in congig.xml file to give correct name and configuration details.  
   widget id="com.mservices.app", Please keep in mind this will be your app in google play store  
   version="1.0.0" , this is the release version control, every time you have to update this version.  
   <name>M Services</name>  
   <description>A M Services App.</description>  
   <author email="mservices@gmail.com" href="https://www.mservices.com/">M Services</author>  
   
   To know details about the config.xml reffer the below link for more details:   
   https://cordova.apache.org/docs/en/latest/config_ref/  
   
8) Before going to publish the app to google store you have to create a build release by the following command.  
   "ionic cordova build --release android"  
   (you can also execute "ionic cordova build --release ios" to publish the app to iphone)  
9) "ionic cordova emulate android"  



## STEP : To Generate APK from Android Studio

1) You may get details in the below link:  
https://developer.android.com/studio/publish/index.html  

2) Sign your App first you need to generate the APK and you can do that from Android Studio:  
   Open Android Studio by selecting the "Open an existing Android Studio Project"  
   Select the android folder from the platform folder of your project location, which is generated   
   by the following command "ionic cordova platform add android" in previous step   
   Example:  D:\AngularJs-Workspace\Angular2IonicPOC\MServicesMobile\platforms  
3) In Android Studio go to Build->Generate Signed APK->Create New  
4) Enter all the fields and click ok  
   Key Store Path: C:\Users\<User Name>\Keystore\mservices-android.jks (You can create any folder under user   directory to save your jks file)  
   Password: Apple1000001  
   Confirm Password: Apple1000001  
   Alias: MServicesKey  
   Validy: 25 Years  
   First and Last Name: M Molla  
   Organizationl unit: M Services  
   Organization: M Services  
   City or Locality: Charlotte   
   State or Provine: NC   
   Country: US  

5)Click Next   
  a) APK Destination folder by default will be selected as below no need to change any thing.  
     D:\AngularJs-Workspace\Angular2IonicPOC\MServicesMobile\platforms\android\app  
  b) select bulid type as release   
  c) select both the signature versions:(dont forget to select both the check box below)  
     i) V1 (Jar Signature) ii) V2 (Full APK Signature)  
6) And Click Finish  
7) It will automatically build and generate a jks file  in the following location "app-release.apk"  
  D:\AngularJs-Workspace\Angular2IonicPOC\MServicesMobile\platforms\android\app\release  



## STEP: To Publish the App in Google Play store:  

1) Search in google "google play store console"  
   Go to the following sign up and pay $25  
   https://play.google.com/apps/publish/  

2) Create Application  
3) Fill all the required details in store listing , and save as draft.  
4) App Releases -Upload your apk file "app-release.apk" and enter the required details and save.  
5) Update Pricing and distribution details and save  
6) Update content rating.  
7) Now again go to App Release and Edit and rollout the app for publising in the store finally.  



                        **NOW ENJOY THE APP FROM APP STORE**  
                                 **END**




## Some reference links

https://ionicframework.com/docs/  
https://ionicframework.com/docs/v1/guide/publishing.html  
https://cordova.apache.org/docs/en/latest/config_ref/  
https://developer.android.com/studio/publish/index.html  














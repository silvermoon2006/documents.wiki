Steps to create an angular-ionic app for android and ios (for develop ios app must need a mac system to test the app).

==================================================================================================================
STEP : Angular ionic setup and development
==================================================================================================================

1) Step 1:
First install the node js to your system

2) Step 2:
Install ionic and cordova globally to run and develop the app and use the below command to install the ionic and cordova
"npm install ionic cordova -g"
NB: The reason of installing the ionic and cordova globally so that you can access from any where in your computer for the development. 

3) Step 3: 
Install ionic and cordova globally to run and develop the app and use the below command to install the ionic and cordova
"ionic start <MyAppName> --type=ionic-angular"
It will ask you option to select which type of app you nat to develop (simple blank page/ navigation option etc), 
you can chose any one which you wnat to develop and go ahead.
At the end of the installation it may ask you to register in ionic site, you may avoid this.
 
4) Step 4:
After creating the app, now you go inside the app folder and the below command from the terminal.
ionic serve
It will start your app and you can view the app from local host
http://localhost:8100/

5) Step 5:
Some important commands:
"ionic start <MyAppName> blank --type=ionic-angular"   :This will create a blank template, else if you give tab it will create tab template.
tabs (ionic start PROJECT_NAME tabs --type=ionic-angular ) to start with a basic tabs navigation (you'll learn more about tabs in the next lectures!)
sidemenu (ionic start PROJECT_NAME sidemenu --type=ionic-angular ) to start with a basic sidemenu navigation (you'll learn more about sidemenus in this course section!)
tutorial (ionic start PROJECT_NAME tutorial --type=ionic-angular ) to start with the official Ionic 2 tutorial setup

To create a new page use the below command:
"ionic generate page <PageName>"


==================================================================================================================
STEP : Install Android Studio and do the setup of environment variable.
==================================================================================================================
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


==================================================================================================================
STEP : Make your app ready for publishing to google app store
==================================================================================================================
1) "ionic cordova platform add android" 
2) "ionic cordova build android --device" : To build the app in your device connected by USB
3) "ionic cordova run android --device" : To run the app in your device connected by USB
4) update icon.png and splash.png under resource folder of your project
   icon.png file size should be 1024 width X 1024 height: This will be your application icon
   splash.png file size should be 2208 width by 2208height: This will be the bacground which will display at the time lodaing the app behing the busy icon 
5) after updating use "ionic cordova resources" command to generate the icons for all devices in android and ios folder.
6) "ionic cordova run android --device": to run the app in connected device.
7) update the following in congig.xml file to give correct name and configuration details.
   widget id="com.mollaservices.app", Please keep in mind this will be your app in google play store
   version="1.0.0" , this is the release version control, every time you have to update this version.
   <name>Molla Services</name>
   <description>A Molla Services App.</description>
   <author email="mollaservices@gmail.com" href="https://www.mollaservices.com/">Molla Services</author>
   
   To know details about the config.xml reffer the below link for more details:
   https://cordova.apache.org/docs/en/latest/config_ref/
   
8) Before going to publish the app to google store you have to create a build release by the following command.
   "ionic cordova build --release android"
   (you can also execute "ionic cordova build --release ios" to publish the app to iphone)
9) "ionic cordova emulate android"


==================================================================================================================
STEP : To Generate APK from Android Studio
==================================================================================================================
1) You may get details in the below link:
https://developer.android.com/studio/publish/index.html

2) Sign your App first you need to generate the APK and you can do that from Android Studio:
   Open Android Studio by selecting the "Open an existing Android Studio Project"
   Select the android folder from the platform folder of your project location, which is generated 
   by the following command "ionic cordova platform add android" in previous step 
   Example:  D:\AngularJs-Workspace\Angular2IonicPOC\MollaServicesMobile\platforms
3) In Android Studio go to Build->Generate Signed APK->Create New
4) Enter all the fields and click ok
   Key Store Path: C:\Users\Monirul Molla\Keystore\mollaservices-android.jks (You can create any folder under user directory to save your jks file)
   Password: Moni743424
   Confirm Password: Moni743424
   Alias: MollaServicesKey
   Validy: 25 Years
   First and Last Name: Monirul Molla
   Organizationl unit: Molla Services
   Organization: Molla Services
   City or Locality: Kolkata
   State or Provine: West Bengal
   Country: IN

5)Click Next 
  a) APK Destination folder by default will be selected as below no need to change any thing.
     D:\AngularJs-Workspace\Angular2IonicPOC\MollaServicesMobile\platforms\android\app
  b) select bulid type as release 
  c) select both the signature versions:(dont forget to select both the check box below)
     i) V1 (Jar Signature) ii) V2 (Full APK Signature)
6) And Click Finish
7) It will automatically build and generate a jks file  in the following location "app-release.apk"
  D:\AngularJs-Workspace\Angular2IonicPOC\MollaServicesMobile\platforms\android\app\release


=================================================================================================================
STEP: To Publish the App in Google Play store:
=================================================================================================================
1) Search in google "google play store console"
   Go to the following sign up and pay $25
   https://play.google.com/apps/publish/

2) Create Application
3) Fill all the required details in store listing , and save as draft.
4) App Releases -Upload your apk file "app-release.apk" and enter the required details and save.
5) Update Pricing and distribution details and save
6) Update content rating.
7) Now again go to App Release and Edit and rollout the app for publising in the store finally.


====================================================================================================================
====================================================================================================================
===============================NOW ENJOY THE APP FROM APP STORE=====================================================
=============================================END====================================================================


















Some of the important thing which needs to remember and follow in future

https://ionicframework.com/docs/
https://ionicframework.com/docs/v1/guide/publishing.html
https://cordova.apache.org/docs/en/latest/config_ref/
https://developer.android.com/studio/publish/index.html







Lecture 21:
If your project uses Ionic 3 (check the package.json to see the version number), ionic generate page XY  will give you a slightly different output than shown in the videos:
a) You get an additional .module.ts  file: This file might contain a little bug, make sure it uses IonicPageModule.forChild(...)  and also import { IonicPageModule } from 'ionic-angular'   and NOT IonicModule.forChild(...) !
b) Your page will be named YourName  and not YourNamePage . Refer to it as YourName  in your code then (and not YourNamePage ).
Besides that, it works the same. Make sure to add it to your declarations[] and entryComponents[] array in AppModule and you should be good to go.



Lecture 30:
Besides the page you want to go to and data you want to pass along, you can pass a third argument to push() (and a first argument to pop()): Navigation Options
These options allow you to configure the page transition. You do set your own configuration by passing a JS object where you may set the following properties:
    animate (boolean): Whether or not the transition should animate.
    animation (string): What kind of animation should be used.
    direction (string): The conceptual direction the user is navigating. For example, is the user navigating forward, or back?
    duration (number): The length in milliseconds the animation should take.
    easing (string): The easing for the animation.
Example:
    this.navCtrl.push(NewPage, {}, {
        direction: 'back', // default for push is 'forward'
        duration: 2000, // 2 seconds
        easing: 'ease-out'
    });
	
	
	
Lecture 98:	
Step-by-step Guide for Building for iOS and Android
Section 5, Lecture 98

Where to find more Information

More information can be found in the Ionic 2 Docs: https://ionicframework.com/docs/intro/deploying/

Also have a look at the official Cordova Docs (for the different platforms):

    Android: https://cordova.apache.org/docs/en/latest/guide/platforms/android/
    iOS: https://cordova.apache.org/docs/en/latest/guide/platforms/ios/

ionic build  vs ionic run  vs ionic emulate  - When to use what?

We have three commands which all have something to do with building our app (for real devices or simulators).

ionic build ios  or ionic build android  builds the app for the specified platform. "Build" means: It converts our web app into a real native application (=> the Cordova build process is triggered).

You need to run this command if you plan to open the built project in Android Studio or XCode.

ionic run ios  or ionic run android  also builds the project but then also ships the project to a connected device. Use this command if you don't want to use Android Studio or XCode to launch the app on your device.

Important: When running your app on an iOS device for the first time you MUST launch it through XCode first (because your app needs to get signed). You will also need to accept this app on your phone. Find more information here: https://ionicframework.com/docs/setup/deploying/#ios-devices

If you don't want to use your real device (or you don't have one), you can use a simulator.

ionic emulate ios  or ionic emulate  android runs your app on an existing simulator or launches an simulator if none is present. For Android, this will only work if you created a virtual device using the Android Virtual Device Tool. Find more information about this here: https://developer.android.com/studio/run/managing-avds.html



Lecture 163

The token we use here is a JWT => JSON Web Token. You learn more about this technology in the following article: https://jwt.io/
During the compilation process, Cordova will convert our code such that it actually is not stored in localStorage  (we don't have that on a mobile device) but in an appropriate other space, preferably a SQLite database.

	
To setup android at your local:
"ionic cordova platform add android" 
"ionic cordova run android --device"
TODO:
1) See again why platform and plugins folder for in Section 16 of the course.
2) www folder is for web app and generally we should not touch the folder, it will automatically manage by ionic and angular.
3) config.xml - The place where we mention the app name and all.
ionicframework.com/docs
4) Revisit section 17, 31, 41, 63, 64, 68  of the course.
5) Also Revisit section 126, 147 of the course.












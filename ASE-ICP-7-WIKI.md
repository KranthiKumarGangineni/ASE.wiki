Professor : Yug Yung Lee

Team Id : 2-1

Name: Kranthi Kumar Gangineni

Mail Id: kgh68@mail.umkc.edu

Class Id : 6


**In this ICP, we are going to create Login and Register screens and saving the data to Firebase Auth and Uploading Images to Firebase Database**

**1) Creating a Project in Firebase,**
***

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/FirebaseAddingIonicProject.PNG)


**2) Giving Project Details,**
***

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/FirebaseAddProjectFirebaseStorage.PNG)


**3) Now, integrating Firebase to the app**
***

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/AddingFirebaseToApp.PNG)


**4) Enabling Email Authentication in Firebase to App**
***


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/FirebaseEnableEmailPasswordSignIn.PNG)


**5) Once Configurations in Firebase are done, we need to copy the Config file in Firebase to the app we are going to create like below**
***

`<script>`
  `// Initialize Firebase`
  `var config = {`
    `apiKey: "AIzaSyAdcR_npYugWmJjuGuouk3kGiSU8BXjMDc",`
    `authDomain: "fir-storage-7df21.firebaseapp.com",`
    `databaseURL: "https://fir-storage-7df21.firebaseio.com",`
    `projectId: "fir-storage-7df21",`
    `storageBucket: "fir-storage-7df21.appspot.com",`
    `messagingSenderId: "951418159139"`
  `};`
  `firebase.initializeApp(config);`
`</script>`


**6) Pulled the Source Code and added changes like above to save the details to my account**


**7) Now, adding onClick Events for Login/Register**

_a) Login:_

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/LoginCode.PNG)


_b) Register_

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/RegisterCode.PNG)


_c) Scenarios of Login/Register:_

Fields empty for Login/Register:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/FieldsEmptyError.PNG)

Invalid Login Email when Registering:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/EmailFieldError.PNG)


Invalid password length when Registering:


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/PasswordLengthError.PNG)


If Registering User Already exist:


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/UserAlreadyExist.PNG)


If Login is Invalid:


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/InvalidLogin.PNG)


Successful Login:


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/SuccessfulLogin.PNG)


Successful Registration:


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/SuccessfulRegistration.PNG)


Registered users using this App,


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/SavedAuthFirebase.PNG)

Once, we are successfully Logged In/Registered.. UI will be like below in Ios Mobile,

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/HomeUI.jpg)


We can click on Camera Icon and take any picture  --> Click on "Use Taken"..

Then Image upload will happen to Firebase Database with the user's respective Uid.

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/StoredImageFirebase.PNG)


Image will be displayed in Mobile once Image upload happened,


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/MobileUpload.PNG)

On Click of Logout, leading to Login Page again:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/LogoutCode.PNG)


**Tried to add "Facebook" auth of Firebase,**
***

Created a App in "https://developers.facebook.com/" and added a BundleId which will be in config.xml of our code like below:

`<widget id="com.ionicframework.imageapp310477" version="0.0.1" xmlns="http://www.w3.org/ns/widgets" xmlns:cdv="http://cordova.apache.org/ns/1.0">`

Bundle Id will be value of "id" attribute given above,

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/FacebookAddIonic.PNG)

Now, Installed Facebook Plugin like below:


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/FacebookAddingPlugin.PNG)

Installed Facebook Native like below,

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/FacebookInstallNative.PNG)


We can also configure Facebook for Firebase Auth by enabling Facebook Authentication in Firebase,
We need to give our AppId that is generated and Secret Key as well,


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/FacebookFirebaseEnable.PNG)


Now, tried Cardova Oauth (Which will validate Facebook Details) like below code giving App Id created for this App from Facebook:

 `$scope.facebooklogin = function(){`
        `$cordovaOauth.facebook("567545510274178", ["email", "public_profile"], {redirect_uri: "http://localhost/callback"}).then(function(result){`
        `console.log("Successful");`
    `},  function(error){`
            `alert("Error: " + error);`
    `});   `
    `}`

But in my mobile it's going to a page like below:

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-7/Documentation/FacebookInMobileError.jpg)

WIKI Link : https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-7-WIKI

Team member WIKI : https://github.com/Yuvesh95/CS5551-ASE-Part1/wiki/ICP-7

ICP link: https://github.com/KranthiKumarGangineni/ASE/tree/master/ASE-7

References: https://javebratt.com/ionic-2-facebook-login/
https://console.firebase.google.com/
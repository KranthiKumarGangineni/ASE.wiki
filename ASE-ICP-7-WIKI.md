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


**7) Now, adding some validations for Login and Register screens**


WIKI Link : https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-7-WIKI

Team member WIKI : https://github.com/Yuvesh95/CS5551-ASE-Part1/wiki/ICP-7

ICP link: https://github.com/KranthiKumarGangineni/ASE/tree/master/ASE-7

References: https://javebratt.com/ionic-2-facebook-login/
https://console.firebase.google.com/
Professor : Yug Yung Lee

Team Id : 2-1

Name: Kranthi Kumar Gangineni

Mail Id: kgh68@mail.umkc.edu

Class Id : 6


**In this ICP, we are going to create Login and Register screens**


**1) Created a Blank App with Directory named "loginandregister"**

Using command : `ionic start loginandregister blank`

**2) Ran below set of commands,**

`ionic cordova platform add android`
`ionic cordova build android`
`ionic serve -c`

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-6/Documentation/IonicServeCommand.PNG)


**3) Browser will open, with Login Screen by running the 'ionic serve' command**


In Mobile, "Ionic DevApp" is Installed. Using this we can run the Ionic app in our mobile itself.
NOTE: Make sure App Wifi Connection is present and Mobile and Ionic App are connected to same network.

**4) Login UI**
***

_**Mobile:**_

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-6/Documentation/LoginUI.jpg)



_**WEB:**_


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-6/Documentation/SignInWeb.PNG)



**5) On Click of SignIn, Validations are done like below:**

First Importing Required things,

 `import { Component,ViewChild } from '@angular/core';`

Then, fetching the Input Field Values like below,

 `@ViewChild('username') user;`
 `@ViewChild("password") pwd;`

Adding AlertController to show Alerts,

`constructor(public navCtrl: NavController,public alertCtrl : AlertController)`

Validations,


  `signIn() {`
    `if (this.user.value == 'admin' && this.pwd.value == 'admin') {`
        `let alert = this.alertCtrl.create({`
            `title: 'Login Succesful!',`
            `subTitle: 'You are successfully logged in!',`
            `buttons: ['OK']`
        `});`
        `alert.present();`
    `} else {`
        `let alert = this.alertCtrl.create({`
            `title: 'Login Invalid!',`
            `subTitle: 'Invalid Login,please try with valid ones!',`
            `buttons: ['OK']`
        `});`
        `alert.present();`
    `}`
`}`


So, as per above validations.. Fields cannot be Empty and they should match with values 'admin' i.e. Both Username and Password, else error will be thrown.


**Invalid Login in Mobile:**
***

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-6/Documentation/LoginInvalid.jpg)



**Valid Login:**
***

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-6/Documentation/ValidLogin.jpg)



**6) Register UI Web**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-6/Documentation/RegisterWeb.PNG)


**7) Validations are done like below**

First, Using ViewChild to get the Fields from Register Screen,

`@ViewChild('registerusername') registerUser;`
`@ViewChild("registerfirstname") firstName;`
`@ViewChild('registerlastname') lastName;`
`@ViewChild("registerpassword") registerPassword;`
`@ViewChild("registerconfirmpassword") registerConfirmPassword;`

Validation:

`register() {`
    `if (this.registerUser.value == '' || this.firstName.value == '' ||`
        `this.lastName.value == '' || this.registerPassword.value == '' ||`
        `this.registerConfirmPassword.value == '') {`
        `let alert = this.alertCtrl.create({`
            `title: 'Registration Unsuccessful!',`
            `subTitle: 'Fields cannot be empty!',`
            `buttons: ['OK']`
        `});`
        `alert.present();`
    `} else if (this.registerPassword.value != this.registerConfirmPassword.value) {`
        `let alert = this.alertCtrl.create({`
            `title: 'Passwords mismatch!',`
            `subTitle: 'Password and Confirm Passwords are not matched!',`
            `buttons: ['OK']`
        `});`
        `alert.present();`
    `} else {`
        `let alert = this.alertCtrl.create({`
            `title: 'Registration Successful!',`
            `subTitle: 'You are successfully registered!',`
            `buttons: ['OK']`
        `});`
        `alert.present();`
    `}`
`}`

So, as per above validations.. Fields cannot be Empty and Password-Confirm Password should match, else errors will be thrown.

**Empty Fields,**
***

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-6/Documentation/RegistrationEmpty.jpg)


**Password Mismatch**
***


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-6/Documentation/PasswordMismatch.jpg)


**Successful Registration**
***

![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-6/Documentation/SuccessfulRegistration.jpg)




Wiki Link: https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-6-WIKI

Team Member WIKI : https://github.com/Yuvesh95/ICP-6/wiki

Reference: https://www.youtube.com/watch?v=vPOF_DJJeF0

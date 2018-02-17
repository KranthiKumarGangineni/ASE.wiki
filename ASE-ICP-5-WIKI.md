Professor : Yug Yung Lee

Team Id : 2-1

Name: Kranthi Kumar Gangineni

Mail Id: kgh68@mail.umkc.edu

Class Id : 6

_**Android Application to show a Marker on Current Location with Latitude and Longitude**_

**1) Given Required Permissions to 'AndroidManfiest.xml'**


`    <uses-permission android:name="android.permission.INTERNET" />`
    `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`
    `<uses-permission android:name="android.permission.CAMERA" />`
    `<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />`
    `<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />`
    `<uses-permission android:name="android.permission.RECORD_AUDIO" />`
    `<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />`



**2) Checking for Permission in JAVA File if it is Granted or Not, Else Requesting for Permission**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-5/Documentation/GivingPermission.PNG)



**3) Into the CODE Now**


![](https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-5/Documentation/myLocationNullCondition.PNG)


_a) Checking If Location is enabled or Not and Setting it as TRUE if its not enabled._

`if(!mMap.isMyLocationEnabled()) {`
                `// Enable Map if Location is disabled.`
                `mMap.setMyLocationEnabled(true);`
            `}`


_b) Initializing "LocationManager" using getSystemServices._ 

`LocationManager lm = (LocationManager)getSystemService(Context.LOCATION_SERVICE);`

Whereas Constants Value is:

`public static final String LOCATION_SERVICE = "location";`


_c) Using In-Built class "Location" to get lastKnownLocation:_


`Location myLocation = lm.getLastKnownLocation(LocationManager.GPS_PROVIDER);`


Whereas Constant Value is:


`public static final String GPS_PROVIDER = "gps";`

_d) If Location is Null,setting Accuracy and Provider Info_

`// If Location is Null, Set Accuracy and set the Last Known Location using Criteria.`
            `if (myLocation == null) {`
                `System.out.println("myLocation is Null");`
                `Criteria criteria = new Criteria();`
                `criteria.setAccuracy(Criteria.ACCURACY_COARSE);`
                `String provider = lm.getBestProvider(criteria, true);`
                `myLocation = lm.getLastKnownLocation(provider);`
            `}``


_**e) If location is Not Null**_


`if(myLocation!=null){`
                `// Latitude, Longitude setting in LatLng Class.`
                `LatLng userLocation = new LatLng(myLocation.getLatitude(), myLocation.getLongitude());`

                `// Creating Marker with userLocation and a Title.`
                `MarkerOptions currentLocationMarker = new MarkerOptions()`
                        `.position(userLocation)`
                        `.title("User Address : Latitude : "+myLocation.getLatitude()+ " Longitude : "+myLocation.getLongitude());`


                `// Always show the Marker by using Show Info Window`
                `mMap.addMarker(currentLocationMarker).showInfoWindow();`
                `// Zooming the Camera [Input Params: userLocation,width,height,Padding`
                `mMap.animateCamera(CameraUpdateFactory.newLatLngZoom(userLocation, 14), 1500, null);`
            `}`



Setting "LatLang" Object using 'location' Object --> Setting Position, Title using Marker --> Adding Marker to GoogleMap --> Using showInfoWindow() to always show the Marker --> Using Animate Camera using user location, width, height and padding.


Source Code: https://github.com/KranthiKumarGangineni/ASE/blob/master/ASE-5/Source/MyMapsActivity.java


Github Link: https://github.com/KranthiKumarGangineni/ASE/tree/master/ASE-5


Wiki Link: https://github.com/KranthiKumarGangineni/ASE/wiki/ASE-ICP-5-WIKI


Technical Partner Wiki Link: 
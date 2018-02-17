# Objective : To create an android app using google maps API, to show the current location of the user with a marker

**Submitted by**

**Member 1 : Ruthvic Punyamurutla**

**Class Id : 30**

**Member 2 : Navya Ramya Sirisha**

**Class Id : 26**

# Features : App shows the current location of the user and also displays the address of the location, above the marker

Initial step is to set up android studio and install required SDK tool. Then generate the google maps API key.

Find the below screen shot of the key generated.

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP5/Documentation/Key_generated.JPG)

One we generate the key, the next step is to add the key to AndroidManifest.xml and then 
given permissions to the app in the same file. Both the steps are shown in the below image.

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP5/Documentation/API_key.JPG)

Using the google maps api, we generate the map and to add marker we use the addMarker() method.
Find the below screen shot

![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP5/Documentation/Marker_code.JPG)

Using the source code and running the application on mobile, we find the map with current location
details and marker above it as shown in the below screen shot.

In case the app does not show the location, go to **settings -> apps -> go to created app -> permissions -> give all the required permissions**


![](https://github.com/Ruthvicp/ICP_Team_11-2/blob/master/ICP5/Documentation/Output_ss_ICP5.png)

We find the current location of the user with a marker in red. On clicking it, we find 
the address of the current location in text above the marker.

# ICP partner's git hub wiki link is given below

https://github.com/navyaramyasirisha/ICP_ASSIGNMENTS/wiki/GOOGLE-MAPS-CURRENT-LOCATION-FINDER

# References

https://developers.google.com/maps/documentation/android-api/current-place-tutorial?refresh=1#api-key

https://developer.android.com/reference/android/location/Geocoder.html


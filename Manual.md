### Installing and modifying the App:

If you just want to run the apk, install it with SideQuest:

[[How to install the App? · cgtuebingen/spatial_xr Wiki · GitHub](https://github.com/cgtuebingen/spatial_xr/wiki/How-to-install-the-App%3F)]

If you want to open and modify it in Unity you need to have Unity (2022.3.30f1 or higher) installed. To open the project, clone our repository or download the "UnityProjekte" folder with everything in it. Now open your Unity Hub and press **add project from disk**. Then select the folder where you have downloaded the project and select the folder inside the "UnityProjekte" folder. Then the project should appear in the list of available projects. Run it and have fun with it!

If you want to use your own api key, search in the unity project for a script named "APIKey" and insert your own key there. We are using the free api version from https://openweathermap.org/ in the build apks.

If you you are using another api, please make changes, if needed in the "WeatherGetter" script.

![ApiScript1](https://github.com/user-attachments/assets/bac2841e-d595-4f37-9207-1ed1d1289f12)
![ApiScript2](https://github.com/user-attachments/assets/b8aaa996-2539-44a0-ba1f-e7aeadccc39f)


To build the modified app, go to the top bar in Unity > File > Build Settings and make sure that you have selected the same settings as shown in the image below. If everything is fine, hit the build button and select a folder to save the apk-file, which you can install on your device. Another option is to build directly to the device, here you need to select a "Run Device" in the Build Settings and hit "Build And Run".

![BuildSettings](https://github.com/user-attachments/assets/34d6e1f9-4a5a-4a8f-aa1c-73c18849dd69)


### Functions inside the app:

##### Selecting a location with the hand/controller:

The simplest way to select a location is to use your hands (or controllers) and to just press on a location on the globe. This will open the "Zoom map" right next to the globe, where a more detailed map view will appear. You can select a more precise location by tapping the map. On the zoom map you can scroll by swiping your hand/controllers.

![openMap](https://github.com/user-attachments/assets/fe7bf7a9-ee26-468e-b2f3-ca2792514604)

![swipemap](https://github.com/user-attachments/assets/703c426a-dfe5-4937-8ad7-7002e3cac9d4)

##### Selecting a location with the keyboard:

To type in a location's name you just need to hit the text, which says "Loading" or where the currently selected city is displayed. There is a hitbox set, as shown in the picture below.

![HitBoxCity](https://github.com/user-attachments/assets/9cf0bddf-fe8b-44cc-b562-e192c2facd84)

By clicking the city a keyboard will appear in front of you, where you can type in the name of another city. Hit enter on the keyboard and it will disapear and the weather in the now selected city should be shown. Beware of spelling mistakes, there is no auto-correction!

![ControllerKeyboard](https://github.com/cgtuebingen/spatial_xr/blob/main/Bilder/ControllerKeyboard.gif?raw=true)
![ControllerKeyboard](https://github.com/cgtuebingen/spatial_xr/blob/main/Bilder/FingerKeyboard.gif?raw=true)

##### Rotating the globe:

To rotate the globe, take a look at it's base. There, you will two buttons on the sides. If you hit the right one, the globe will spin clockwise. The left button will rotate the globe counterclockwise. If you cant find the buttons, take a look at the images below.

![RotationGif](https://github.com/cgtuebingen/spatial_xr/blob/main/Bilder/Rotation.gif?raw=true)

##### Moving the globe to a different location:

To move the globe to a different location, you need to grab it at the holo projector, which is located below the globe in the center of the base ring. You can grab it with the hands or with the grip/grab button on the controller:

![HandGrab](https://github.com/user-attachments/assets/f30d2bef-cbff-4bae-a780-8be2a27075ea)
![ControllerGrab](https://github.com/user-attachments/assets/67393ff9-7811-4c4f-8900-ff9dd7d4237f)

With the controller you can also aim at the holo from a distance and move it with a ray.

![Placewithray](https://github.com/user-attachments/assets/75b6e258-8b5f-4f91-9feb-062a1dfc6678)

##### Using the Zoom:

To zoom in and out, when using the zoom map, take a look at the base ring with the clock. Next to the clock, there are 2 buttons. To the right you have a "+"-Button to zoom in, to the left you have a "-"-Button to zoom out. Use them, when the map is open, to zoom in or out.


![RightZoom](https://github.com/user-attachments/assets/33fb7e22-58bc-46e4-8592-2fb216f30afb)
![LeftZoom](https://github.com/user-attachments/assets/afe937fc-1c15-40bc-878c-c73d319fb554)


##### Adjusting the time (weather forecast):

Take a look at the digital clock, shown below the globe. It has the layout:

[hh : mm | DD.MM.YYYY]

You have 2 active hit boxes, where you can change the time and date. One is for the hours, the other one is for the days. The api that we use allows forecasts up to 7 days.

![UhrEinstellung](https://github.com/user-attachments/assets/3e980471-a95b-47c3-b06a-6f3395809ea8)

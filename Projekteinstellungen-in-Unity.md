# VR/MR/XR Development with Unity:

## Preparation:

First, ensure in the Unity Hub that the installed Unity version supports Android, as the Horizon OS used in the Meta Quest 3 is based on Android.

You can recognize this in the Unity Hub:

![AndroidSupported](https://github.com/cgtuebingen/spatial_xr/assets/148374221/7b246c8f-e3f0-44d4-997f-05ae1c375445)

Furthermore, a Quest with an activated, set up developer account should be available (note that the debug mode and developer mode must be active on the headset and in the app! It is best to connect the headset via cable!).

## Creating the Project:

There are several options:

* Use a pre-made VR template 
![VR Template](https://github.com/cgtuebingen/spatial_xr/assets/148374221/3d2b0f00-ae5b-4eb2-9996-cab7c47f2845)

* Use a pre-made MR template
![MR Template](https://github.com/cgtuebingen/spatial_xr/assets/148374221/aa598a4d-615a-4edb-a2ff-12f05d1d5311) 

* Use a 3D template and set everything manually (which is explained in more detail below)
![3D Template](https://github.com/cgtuebingen/spatial_xr/assets/148374221/bfa5064b-c498-4dd0-a897-56259c5f7625)

It is best to directly load a project with URP (Universal Render Pipeline) installed (a must for OpenXR with Meta!).

To create the project, press Create Project. You can also select the folder where you want to save the project files (right side in the project creation window).

### Activating XR in the 3D Template

For MR development, we need several packages, which can be obtained from the Plugin Manager (all with dependencies):
* AR Foundation [com.unity.xr.arfoundation]
* OpenXR Plugin [com.unity.xr.openxr]
* Unity OpenXR Meta [com.unity.xr.meta-openxr]
* XR Core Utilities [com.unity.xr.core-utils]
* XR Interaction Toolkit [com.unity.xr.interaction.toolkit]
* XR Legacy Input Helpers (for older versions) [com.unity.xr.legacyinputhelpers]
* XR Plugin Management [com.unity.xr.management]

To convert the "normal" 3D template to MR development, follow these steps:

1. Navigate to the project settings (top left -> Edit -> Project Settings -> XR Plugin Management [at the very bottom of the list])
![UnityProjectSettings](https://github.com/cgtuebingen/spatial_xr/assets/148374221/b6e27974-60bc-4c60-966c-0d1bd50243fd)
You need to install XR Plugin Management if it hasn't been done already.

2. In the XR Plugin, you need to activate several options. Note that for development on the Quest 3, there are multiple options. You can choose either Oculus as the plugin provider or OpenXR. If you only want to develop for the Oculus Quest 3, it is recommended to choose Oculus. However, if you want cross-platform compatibility, meaning the ability to run the app on headsets from other manufacturers, OpenXR is the better choice. We choose OpenXR here. For a detailed view of which plugin provider is suitable for whom, refer to: [Unity - Manual: VR development in Unity](https://docs.unity3d.com/Manual/VROverview.html) under the subheading "VR provider plug-ins."

3. After downloading and activating the OpenXR Plugin, you will encounter a warning during the initial setup:
![OpenXRWarning](https://github.com/cgtuebingen/spatial_xr/assets/148374221/e410e821-280a-4eb5-b9ef-176784d565a1)
Here, you need to click on the warning triangle and simply press "Fix"/"Fix All" where "Fix" is offered.

4. In the OpenXR Plugin, several settings need to be configured as shown in the screenshots: 
![OpenXR-AllFeatures](https://github.com/cgtuebingen/spatial_xr/assets/148374221/24e0dd64-f103-4705-bf13-793b9dfd89bc)
![OpenXR-MetaQuest](https://github.com/cgtuebingen/spatial_xr/assets/148374221/00150c39-b10a-4959-91a2-71e8f84fc601)
![grafik](https://github.com/cgtuebingen/spatial_xr/assets/148374221/bb0d4d8a-80e6-44a5-8423-ff97d60595e6)
In the project validation, everything should be handled with "Fix All" and fixed manually if necessary.

5. In File->Build Settings, the headset should now appear after refreshing: <br>
![BuildSettings](https://github.com/cgtuebingen/spatial_xr/assets/148374221/7ae4bde7-ed92-42fb-8884-623412144541)
<br> It is also important to be in the Android section since a modified Android version runs on the Quest.

6. With the selected headset, click on "Build and Run" to compile the application and send it to the headset for execution.

With that, the project settings should be in order. What is needed in the scene for smooth VR/AR operation is described in another wiki.

<!-- ### Useful Unity Packages:
* AR Package: <br>
![](https://github.com/cgtuebingen/spatial_xr/assets/148374221/45707529-562f-4427-b0e3-30eba306ceda)
* VR Package: <br>
![grafik](https://github.com/cgtuebingen/spatial_xr/assets/148374221/050bf262-e378-41f6-878d-be0b9f051adf)
* Universal RP (Render Pipeline)
-->
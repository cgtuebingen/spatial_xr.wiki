# VR/MR/XR Entwicklung mit Unity:

## Vorbereitung:

Zunächst muss im Unity Hub sichergestellt werden, dass die installierte Unity Version auch Android unterstützt, da das in der Meta Quest 3 eingesetzte Horizon OS auf Android basiert.

Im Unity Hub erkennt man dies daran:

![AndroidSupported](https://github.com/cgtuebingen/spatial_xr/assets/148374221/7b246c8f-e3f0-44d4-997f-05ae1c375445)


Des Weiteren sollte eine Quest mit Aktivierten, eingerichteten Entwickleraccount vorhanden sein (Achtung der Debug Modus und Entwicklermodus muss auf der Brille und in der App Aktiv sein! Am besten die Brille über Kabel verbinden!).

## Erstellen des Projektes:

Hier gibt es mehrere Möglichkeiten:

* Ein vorgefertigtes VR Template verwenden 
![VR Template](https://github.com/cgtuebingen/spatial_xr/assets/148374221/3d2b0f00-ae5b-4eb2-9996-cab7c47f2845)

* Ein vorgefertigtes MR Template verwenden
![MR Template](https://github.com/cgtuebingen/spatial_xr/assets/148374221/aa598a4d-615a-4edb-a2ff-12f05d1d5311) 


* Ein 3D Template verwenden und alles manuell einstellen (auf welches hier genauer eingegangen wird)
![3D Template](https://github.com/cgtuebingen/spatial_xr/assets/148374221/bfa5064b-c498-4dd0-a897-56259c5f7625)
Am besten man lädt hier direkt ein Projekt mit URP (Universal Render Pipeline) installiert. (Ist für OpenXR mit Meta ein muss!)

Zum Erstellen des Projektes auf Create Projekt drücken. Es lassen sich davor auch die Order auswählen, in welchen man die Projektdateien Speichern möchte (rechte Seite im Projekterstellungsfenster).

### Aktivieren von XR im 3D Template

Fürs MR Development brauchen wir noch einige Pakete, welche man im Plugin Manager bekommen kann (alle mit Dependencies):
* AR Foundation [com.unity.xr.arfoundation]
* OpenXR Plugin [com.unity.xr.openxr]
* Unity OpenXR Meta [com.unity.xr.meta-openxr]
* XR Core Utilities [com.unity.xr.core-utils]
* XR Interaction Toolkit [com.unity.xr.interaction.toolkit]
* XR Legacy Input Helpers (für alte Versionen) [com.unity.xr.legacyinputhelpers]
* XR Plugin Management [com.unity.xr.management]

Um das "normale" 3D Template auf MR Development umzustellen, muss man folgende Schritte ausführen:

1. In die Projekteinstellungen navigieren (oben links -> Edit -> Project Settings -> XR Plugin Management [ganz unten in der Liste])
![UnityProjectSettings](https://github.com/cgtuebingen/spatial_xr/assets/148374221/b6e27974-60bc-4c60-966c-0d1bd50243fd)
Das XR Plugin Management muss man installieren, falls noch nicht geschehen.

2. Im XRPlugin muss man nun einige Optionen aktivieren. Es gilt zu beachten, dass man hier für die Entwicklung auf der Quest 3, mehrere Möglichkeiten hat. Man kann sowohl Oculus als Plugin Provider auswählen, als auch OpenXR. Wenn man nur für die Oculus Quest 3 entwickeln möchte, empfiehlt sich Oculus zu wählen. Wenn man aber Cross-Platform Kompabilität haben möchte, also die Möglichkeit die App auch in Brillen anderer Hersteller auszuführen, so ist OpenXR die bessere Wahl. Wir wählen hier OpenXR. Für eine genaue Ansicht, welcher Plugin Provider, für wen geeignet ist, gibt es auf der Seite: [Unity - Manual: VR development in Unity](https://docs.unity3d.com/Manual/VROverview.html) im Unterpunkt "VR provider plug-ins".

3. Nach herunterladen und Aktivieren vom OpenXR Plugin, wird man bei erstmaliger Einrichtung eine Warnung vorfinden:
![OpenXRWarning](https://github.com/cgtuebingen/spatial_xr/assets/148374221/e410e821-280a-4eb5-b9ef-176784d565a1)
Hier muss man auf das Warndreieck klicken und bei den Punkten, wo "Fix" angeboten wird einfach "Fix"/"Fix All" drücken.

4. Im OpenXR Plugin müssen nun noch einige Einstellungen vorgenommen werden, entsprechend den Screenshots: 
![OpenXR-AllFeatures](https://github.com/cgtuebingen/spatial_xr/assets/148374221/24e0dd64-f103-4705-bf13-793b9dfd89bc)
![OpenXR-MetaQuest](https://github.com/cgtuebingen/spatial_xr/assets/148374221/00150c39-b10a-4959-91a2-71e8f84fc601)
![grafik](https://github.com/cgtuebingen/spatial_xr/assets/148374221/bb0d4d8a-80e6-44a5-8423-ff97d60595e6)
In der Projekt Validierung sollte alles mit Fix All behandelt werden und gegebenenfalls manuell fixen.



5. Bei File->Build Settings sollte nun nach Refreshen die Brille angezeigt werden: <br>
![BuildSettings](https://github.com/cgtuebingen/spatial_xr/assets/148374221/7ae4bde7-ed92-42fb-8884-623412144541)
<br> Wichtig ist hier auch, das man im Android Punkt ist da auf der Quest eine modifizierte Android Version läuft.

6. Mit Ausgewählter Brille und auf "Build and Run" wird die Anwendung Compiled und an die Brille gesendet und ausgeführt

Damit sollten die Projekteinstellungen in Ordnung sein. Was in der Szene alles benötigt wird, für reibungslosen VR/AR Betrieb, wird in einem anderen Wiki beschrieben.

<!-- ### Hilfreiche Unity Pakete:
* AR Paket: <br>
![](https://github.com/cgtuebingen/spatial_xr/assets/148374221/45707529-562f-4427-b0e3-30eba306ceda)
* VR Paket: <br>
![grafik](https://github.com/cgtuebingen/spatial_xr/assets/148374221/050bf262-e378-41f6-878d-be0b9f051adf)
* Universal RP (Render Pipeline)
-->
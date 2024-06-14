# Unity AR Szene:
Zunächst stellt sich die Frage: "Welche Objekte benötigen wir in unserer Szene für den AR Betrieb?" <br>
Diese soll hier geklärt werden.

# Installierte Pakete:
-> Siehe anderer Guide:
https://github.com/cgtuebingen/spatial_xr/wiki/Projekteinstellungen-in-Unity


# Liste benötigter Objekte:
* XR Origin(XR Rig)
-> Dieser bekommt als Subkomponente einen AR Camera Manager, der Tracking Modus sollte auf Device gestellt werden. Die Subkomponente der Kamera sollte einen Background Type Solid Color mit voller Transparenz bekommen.
* AR Session
-> Hier müssen AR Input Manager und AR Session als Komponenten hinein.
* XR Interaction Manager
-> Braucht vorerst nur ein XR Interaction Manager.


![Scene](https://github.com/cgtuebingen/spatial_xr/assets/148374221/c1b96f08-9134-465c-9dcb-77cd92c64606)



Und damit hat man auch schon eine Passtrough fähige Szene in Unity. Zum Testen des Passtroughs muss die App in die Brille geladen werden. Controllerfunktionen und Handtracking, sind dabei nicht dabei.

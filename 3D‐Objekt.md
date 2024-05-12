
**Task01**: Wie kommt man von einem Unity Projekt zur Ansicht in der Brille?

XR-Setup in Unity:

1. Erstellen eines Unity-Projekts
2. Installation of required packages:

Gehe zu 'Window' -> 'Package Manager' und installiere die folgenden Pakete aus dem Unity-Registry:
* 'XR Interaction Toolkit': then go to 'Samples' and import 'Starter Assets' as well as 'Hands Interaction Demo'.
* 'XR Plugin Management'
* 'XR Hands': then go to 'Samples' and import 'HandVisualizer'.

3. Projekteinstellungen für die XR-Entwicklung einrichten: 
* Gehe zu 'Edit' -> 'Project Settings' -> 'XR Plug-in Management' und aktiviere 'OpenXR'
* Unter 'XR Plug-in Management' soll jetzt 'OpenXR' stehen, wo man 'Hand Interaction Poses' und 'Hand Tracking Subsystem' mit dem klick aktivieren muss, damit später hand tracking funktioniert


**Task02**: Wie exportiert man aus Blender?

Die Blender-Objekte können als FBX-Dateien exportiert werden.

Für den Export nach Unity ebenfalls wichtig: Alle Skalierungen müssen normalisiert sein. Falls dem nicht so ist, die Modelle im Object Mode selektieren, Ctrl-A drücken und 'Scale' wählen.

video: https://www.youtube.com/watch?v=yloupOUjMOA





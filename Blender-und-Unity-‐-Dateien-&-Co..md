# Blender und Unity:
Zunächst stellt sich die Frage: Warum überhaupt Blender? Reicht Unity nicht aus um unsere 3D Träume zu verwirklichen? Jaein! Unity bietet uns die Möglichkeit unsere 3D Objekte in Echtzeit Applikationen in Szene zu setzen und das macht Unity gut. Was Unity jedoch nicht so gut kann wie Blender, ist das Erstellen und Bearbeiten der 3D Objekte an sich. Natürlich kann man schon vorgefertigte Objekte aus dem Asset Store, oder aus dem Internet verwenden. Jedoch hat man dadurch nicht die volle kreative Freiheit, wie wenn man ein 3D Objekt von grund auf selbst in Blender erstellt und Bearbeitet. Blender ist eine eierlegende Wollmilchsau, im 3D Bereich, die jedoch besonders gut in den Punkten Modeling und Sculpting ausgebaut ist. Punkte, wo Unity auf Importe angewiesen ist. Darum: Will man ein neues 3D Objekt, frei nach seiner Fantasie erstellen -> nutze Blender, willst du es dann in einer Interaktiven AR/VR Umgebung einbinden und erleben, importiere es in Unity und richte ein Projekt ein.

# Unity Standartformat:
Als **Standartformat** für 3D Objekte gibt uns Unity in der Dokumentation **.fbx als bevorzugtes Format** an. Stichprobenartige Tests haben jedoch ergeben, dass Unity eigentlich alles an, in gängigen 3D Formaten gespeicherten Objekten nimmt. Ob .fbx, .obj oder sogar .blend, Unity nimmt fast alles an und rendert es im Scene view. In der Dokumentation wurde angegeben, dass intern die "nicht .fbx" Objekte mit dem Toolbasierten Export, nach .fbx exportiert werden. **Es empfiehlt sich also trotzdem die erstellten 3D Objekte als .fbx zu exportieren.** Man kann neue Objekte per Drag and Drop in den Ordnern des Projektfensters in Unity einfügen, oder manuell die Ordner aufsuchen, in welchen das Objekt gespeichert ist und dieses importieren (Assets-> Import...).


![Screenshot (3)](https://github.com/cgtuebingen/spatial_xr/assets/148374221/0b731c6c-4a62-4981-a6b6-2df9d6a4e4f4)


# Blender Export:
Wir haben nun ein wunderschönes 3D Objekt in Blender erstellt und möchten dieses als .fbx Datei exportieren? Wie machen wir das? So:

![Screenshot (4)](https://github.com/cgtuebingen/spatial_xr/assets/148374221/494181ef-dcf0-4984-8fe2-3cd2307a1eed)

Einfach in Blender auf File->Export->FBX auswählen. Und das wäre getan :)

## Achtung: Materialien und Texturen
Wenn das Objekt Materialien, oder Texturen aus blender verwenden soll, muss man im Export Menü für fbx Dateien ein par Optionen ändern.

![Screenshot (5)](https://github.com/cgtuebingen/spatial_xr/assets/148374221/ee7958bb-2db2-4642-a4e3-16611bef8d4b)
Im Export Menü muss bei Path Mode -> Kopieren ausgewählt werden und die eingebetteten Texturen mit einem Klick auf den Button rechts daneben mit exportiert werden. In Unity werden die Texturen trotzdem nicht direkt angezeigt, sie sind noch in der FBX-Datei "verpackt". Sehen kann man sie, wenn man im Unity Objekt Inspektor auf Extract Materials klickt. <br>
![grafik](https://github.com/cgtuebingen/spatial_xr/assets/148374221/8bf5e487-3c02-4aaf-8120-03820d2a9c36)

